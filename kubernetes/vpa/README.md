# Laboratrio 

Este laboratorio consiste en la implementacion del StartupBoot en el VPA para todos aquellos micros que necesiten 
en su arrancada mayor numero de CPU o Memoria se pueda utilizar de esta forma.

1. Crear namespace
kubectl create ns startupboost-lab

2. Crear Deployment
Vamos a usar una imagen que consume CPU al arrancar.
Crea deployment.yaml
Aplicar:
kubectl apply -f deployment.yaml

3. Crear VPA
Crea vpa.yaml
kubectl apply -f vpa.yaml

4. Verificar VPA
kubectl get vpa -n startupboost-lab
kubectl describe vpa cpu-lab-vpa -n startupboost-lab

5. Validar los recuros del pod 
 while true; do                                                                                            130 ↵
  date
  kubectl get deploy -n startupboost-lab  cpu-lab -oyaml | grep -A2 requests: 
  echo "======================================"
  sleep 1
done

while true; do                                                                                            130 ↵
  date
  kubectl describe pod \
$(kubectl get po -n startupboost-lab -o jsonpath='{.items[0].metadata.name}') \
-n startupboost-lab | grep -A5 Requests
  echo "======================================"
  sleep 1
done

6. Ver el consumo de cpu y memoria del pod 

watch -n 0.2 '
kubectl get pod -n startupboost-lab \
-o jsonpath="{range .items[*]}{.metadata.name}{\"\n\"}{.spec.containers[*].resources.requests}{\"\n\n\"}{end}"
'

