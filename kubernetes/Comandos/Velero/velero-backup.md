
# Verificar estado general de Velero
velero version
kubectl get pods -n velero
kubectl get all -n velero

# Crear un backup de un namespace
velero backup create <nombre-backup> --include-namespaces <nombre-namespace>

Opciones útiles

# Incluir múltiples namespaces
velero backup create backup-multi \
--include-namespaces ns1,ns2,ns3

# Excluir recursos específicos
velero backup create backup-miapp \
--include-namespaces my-namespace \
--exclude-resources pods

# Con TTL (tiempo de vida)
velero backup create backup-miapp \
--include-namespaces my-namespace \
--ttl 24h

# Revisar backups:
velero backup get

# Detalle de un backup:
velero backup describe <backup-name> --details
