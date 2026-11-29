
# Revisar restores
velero restore get

# Crear un restore basico 
velero restore create <nombre-restore> --from-backup <nombre-backup>

# Comando para restore con filtro por label
velero restore create <nombre-restore> \
--from-backup <nombre-backup> \
--include-namespaces <namespace> \
--selector <key>=<value>

Ejemplo Practico:
Supongamos:
Backup: backup-miapp
Namespace: my-namespace
Label: app=frontend

velero restore create restore-frontend \
--from-backup backup-miapp \
--include-namespaces my-namespace \
--selector app=frontend

# Comando para restaurar todos los recursos de un backup de un namespace específico 
velero restore create <nombre-restore> \
--from-backup <nombre-backup> \
--include-namespaces <nombre-namespace>

# Comando para restaurar recursos específicos
https://mnt-apis-qa.apps.ambientesbc.lab/private-bancolombia/mt-qa/v1/operations/product-specific/deposits/deposit-account-transactional/account-transactions/debits

Ejemplos prácticos:

- Restaurar solo deployments
velero restore create restore-deployments \
--from-backup backup-miapp \
--include-namespaces my-namespace \
--include-resources deployments

- Restaurar deployments + services 
velero restore create restore-app \
--from-backup backup-miapp \
--include-namespaces my-namespace \
--include-resources deployments,services

# Restaurar UN Recurso Específico por Nombre o Label


🔹 Qué hace
Restaura TODO tipo de recursos (deployments, services, configmaps, secrets, etc.)
Siempre que tengan el label app=frontend
Dentro del namespace my-namespace

velero restore create restore-frontend \
--from-backup backup-miapp \
--include-namespaces my-namespace \
--selector app=frontend

🔹 Qué hace
Restaura SOLO deployments
Y además:
solo los que tengan app=my-app

velero restore create restore-my-app \
--from-backup backup-miapp \
--include-namespaces my-namespace \
--include-resources deployments \
--selector app=my-app

