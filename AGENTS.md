# Reglas del Proyecto Node-RED (compass-CAUD)
- Directorio activo: `/var/lib/docker/volumes/nodered_node_red_data/_data`.
- Prohibido reiniciar servicios o contenedores manualmente tras editar `flows.json`.
- Aplicar cambios en caliente mediante API:
  `curl -X POST http://localhost:1880/flows -H "Content-Type: application/json" -H "Node-RED-Deployment-Type: reload"`
