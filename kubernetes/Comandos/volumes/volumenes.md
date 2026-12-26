Procedimiento para revisar los volumnes

comando para identificar los perfiles de los cluster EKS
for perfil in $(aws configure list-profiles); do
  cuenta=$(aws sts get-caller-identity \
    --profile "$perfil" \
    --query Account \
    --output text \
    --no-cli-pager 2>/dev/null)

  if [ -n "$cuenta" ]; then
    echo "$perfil -> $cuenta"
  fi
done


1. Listar los PVC del clúster
kubectl get pvc -A

Este comando muestra:

Namespace.
Nombre del PVC.
PV asociado.
Capacidad.
StorageClass.

2. Identificar el volumen EBS de un PVC

Primero, identifica el PV:
kubectl get pv

Después, consulta el identificador del volumen EBS:
kubectl get pv NOMBRE_PV -o jsonpath='{.spec.csi.volumeHandle}{"\n"}{.spec.awsElasticBlockStore.volumeID}{"\n"}'
Reemplaza NOMBRE_PV por el PV que deseas consultar.

El resultado será similar a:
vol-0df8c8655f8eca733

3. Consultar IOPS y Throughput en AWS

Este es el comando principal que logramos ejecutar correctamente:
aws ec2 describe-volumes \
  --volume-ids vol-0df8c8655f8eca733 \
  --region us-east-1 \
  --profile integracion-prd \
  --query 'Volumes[*].{Volume:VolumeId,Tipo:VolumeType,IOPS:Iops,Throughput:Throughput,Size:Size}' \
  --output table \
  --no-cli-pager

En tu caso obtuvimos: 
Parámetro	Valor
Volumen	vol-0df8c8655f8eca733
Tipo	gp3
IOPS	15000
Throughput	750 MiB/s
Capacidad	4000 GiB

4. Consultar todos los volúmenes EBS de la cuenta

Si quieres revisar todos los volúmenes sin especificar uno individualmente:
aws ec2 describe-volumes \
  --region us-east-1 \
  --profile integracion-prd \
  --query 'Volumes[*].{Volume:VolumeId,Tipo:VolumeType,IOPS:Iops,Throughput:Throughput,Size:Size}' \
  --output table \
  --no-cli-pager

Importante: Este comando muestra todos los volúmenes EBS visibles en la cuenta y región, no solamente los asociados a Kubernetes.

5. Comando adicional: consultar todos los PVC y sus IOPS automáticamente

Nilson, este es especialmente útil para tu trabajo.

Puedes ejecutar el siguiente bloque directamente en tu terminal de macOS:

kubectl get pv -o json | jq -r '
  .items[]
  | select(.spec.csi.driver == "ebs.csi.aws.com" or .spec.awsElasticBlockStore != null)
  | [
      (.spec.claimRef.namespace // "N/A"),
      (.spec.claimRef.name // "N/A"),
      .metadata.name,
      (.spec.csi.volumeHandle // .spec.awsElasticBlockStore.volumeID // "")
    ]
  | @tsv
' | while IFS=$'\t' read -r namespace pvc pv volumen; do

  volumen="${volumen##*/}"

  echo "--------------------------------------"
  echo "Namespace: $namespace"
  echo "PVC: $pvc"
  echo "PV: $pv"
  echo "Volumen EBS: $volumen"

  aws ec2 describe-volumes \
    --volume-ids "$volumen" \
    --region us-east-1 \
    --profile integracion-prd \
    --query 'Volumes[*].{IOPS:Iops,Throughput:Throughput,Size:Size,Tipo:VolumeType}' \
    --output table \
    --no-cli-pager

done


Mi recomendación, Nilson

Guarda especialmente estos tres comandos en tu bitácora técnica:

Objetivo	      Comando
Listar PVC	      kubectl get pvc -A
Identificar EBS	  kubectl get pv NOMBRE_PV -o yaml
Consultar IOPS	  aws ec2 describe-volumes