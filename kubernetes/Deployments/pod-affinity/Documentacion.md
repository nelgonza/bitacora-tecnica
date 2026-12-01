¿Qué es Pod Affinity?

Pod Affinity le dice al scheduler:

"Quiero que este pod se ejecute cerca de otros pods que tengan determinadas etiquetas."

La palabra clave es:

Cerca de otros pods.


Ejemplo de la vida real

Imagina una aplicación compuesta por:
frontend
backend

El frontend realiza miles de llamadas al backend.

Quieres que:
frontend

quede en el mismo nodo donde está:
backend

para reducir:

Latencia.
Tráfico entre nodos.
Saltos de red.

Ahí entra Pod Affinity.

Cluster de ejemplo

Supongamos:
worker-1
worker-2
worker-3

Creamos primero un backend.
Paso 1. Crear Backend
Aplicamos:
kubectl apply -f backend.yaml

Validamos:
kubectl get pods -o wide

Supongamos que queda así:
backend-xxxx   worker-2

Paso 2. Crear Frontend con Affinity

Ahora queremos que el frontend se acerque al backend.
