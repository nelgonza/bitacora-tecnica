Laboratorio práctico en Amazon EKS

Vamos a crear una aplicación que almacene información en un volumen persistente.

Objetivo del laboratorio:

Crear un namespace.
Crear un StorageClass.
Crear un PVC de 5 GiB.
Crear un Pod que utilice ese PVC.
Guardar información.
Eliminar el Pod.
Crear otro Pod y comprobar que los datos permanecen.

Paso 1. Crear un namespace

Ejecuta:  kubectl create namespace laboratorio-volumenes

Paso 2. Verificar los StorageClass existentes

Antes de crear uno, revisemos cuáles existen: kubectl get storageclass
Ejemplo de resultado:
NAME        PROVISIONER
gp2         kubernetes.io/aws-ebs
gp3         ebs.csi.aws.com

Si ya tienes un StorageClass gp3 con el aprovisionador correcto, puedes reutilizarlo y omitir su creación.

Paso 3. Crear nuestro StorageClass

Archivo: storageclass.yaml

Explicacion:
Campo	Significado
name:	Nombre del StorageClass.
provisioner:	Controlador encargado de crear el volumen.
type: gp3	Tipo de volumen Amazon EBS.
WaitForFirstConsumer:	Espera a conocer dónde se programará el Pod para aprovisionar el volumen.
reclaimPolicy: Delete	Al eliminar el PVC, se eliminará el PV y normalmente el volumen EBS asociado.
allowVolumeExpansion:	Permite solicitar una ampliación del volumen.

Aplicamos: kubectl apply -f storageclass.yaml 
Validamos: kubectl get sc gp3-laboratorio 

Atención: reclaimPolicy: Delete es apropiado para este laboratorio, pero en almacenamiento de producción debes evaluar cuidadosamente el riesgo de eliminación de datos.

6. Crear nuestro PersistentVolumeClaim

Archivo: pvc.yaml
Aplicamos: kubectl apply -f pvc.yaml
Validamos: kubectl get pvc -n laboratorio-volumenes 
Es posible que aparezca: 
NAME        STATUS    VOLUME
pvc-datos   Pending

¿Por qué aparece Pending?
Porque configuramos:
volumeBindingMode: WaitForFirstConsumer
Kubernetes espera a que exista un Pod que utilice el PVC antes de aprovisionar el volumen. Esto es normal.

7. Crear un Pod que utilice nuestro PVC

Archivo: pod.yaml
¿Qué hace este Pod?
Vamos por partes.
Primero:
volumeMounts:
  - name: almacenamiento
    mountPath: /datos

Le indicamos que el almacenamiento proviene del PVC llamado pvc-datos.
Por lo tanto, cualquier archivo que guardemos en /datos quedará almacenado en el volumen persistente.

Aplicamos: kubectl apply -f pod.yaml
Validamos: kubectl get pods -n laboratorio-volumenes

Resultado Esperado:
NAME          READY   STATUS
pod-volumen   1/1     Running

Ahora revisamos el PVC:
kubectl get pvc -n laboratorio-volumenes

Resultado Esperado:
NAME        STATUS   VOLUME
pvc-datos   Bound    pvc-xxxxxxxx

Bound significa que el PVC quedó vinculado a un PV.

Podemos identificar el PV con: kubectl get pv
Y comprobar que el volumen fue aprovisionado: kubectl describe pvc pvc-datos -n laboratorio-volumenes

8. Guardar información dentro del volumen

Ahora viene la parte interesante.

Vamos a ingresar al Pod:
kubectl exec -it pod-volumen -n laboratorio-volumenes -- sh

Dentro del contenedor ejecutamos: cd /datos
Creamos un archivo: echo "Hola Nilson, este archivo es persistente" > prueba.txt
Consultamos: cat prueba.txt
Resultado: Hola Nilson, este archivo es persistente
Salimos: Exit
Hasta aquí tenemos un archivo guardado en el almacenamiento persistente.

9. Eliminar el Pod y comprobar la persistencia

Nilson, esta es la prueba más importante.

Vamos a eliminar el Pod: kubectl delete pod pod-volumen -n laboratorio-volumenes
Comprobamos: kubectl get pods -n laboratorio-volumenes
El Pod ya no existe.

Pregunta: ¿se perdió nuestro archivo?

Vamos a comprobarlo.

Creamos nuevamente el Pod: kubectl apply -f pod.yaml
Esperamos a que esté listo:
kubectl wait --for=condition=Ready \
  pod/pod-volumen \
  -n laboratorio-volumenes \
  --timeout=180s

Ahora consultamos directamente el archivo:
kubectl exec pod-volumen \
  -n laboratorio-volumenes \
  -- cat /datos/prueba.txt

Resultado esperado:
Hola Nilson, este archivo es persistente
¡Excelente!

Acabamos de comprobar que el archivo permanece aunque eliminemos y recreemos el Pod, porque está almacenado en el volumen persistente.
