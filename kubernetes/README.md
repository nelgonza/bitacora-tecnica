kubectl es la herramienta cliente que tengo instalada en mi Mac para administrar mis clústeres Kubernetes en AWS EKS. Cada clúster tiene su propia versión de Kubernetes. Como buena práctica, debo mantener mi versión de kubectl igual, una versión menor por debajo o una por encima de la versión del API Server del clúster.

kubectl version
Te muestra ambas versiones:

Client Version: versión de kubectl en tu Mac.
Server Version: versión de Kubernetes del clúster EKS al que estás conectado.

