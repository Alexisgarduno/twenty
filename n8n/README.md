# Flujos de n8n

## Levantar n8n en local

```bash
docker volume create n8n_data

docker run -d --name n8n --restart unless-stopped \
  -p 5678:5678 \
  -e GENERIC_TIMEZONE="America/Mexico_City" \
  -e TZ="America/Mexico_City" \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Abre http://localhost:5678 y crea la cuenta de administrador.

## Importar un flujo

En el editor: menú **...** > **Import from File**, elige el JSON de `workflows/` y publícalo.

Por CLI:

```bash
docker cp workflows/fixya-solicitud.json n8n:/tmp/flujo.json
docker exec n8n n8n import:workflow --input=/tmp/flujo.json
docker exec n8n n8n publish:workflow --id=FixYaSolicitud01
```

## `workflows/fixya-solicitud.json`

Recibe una solicitud de servicio de FixYa, la valida, calcula la prioridad y asigna al técnico disponible con mejor calificación para ese servicio y zona.

- Endpoint: `POST /webhook/fixya/solicitud`
- Body: `nombre`, `telefono` (10 dígitos), `servicio`, `zona`, `descripcion`, `urgente` (opcional)
- Servicios válidos: `plomeria`, `electricidad`, `cerrajeria`, `aire_acondicionado`, `electrodomesticos`

| Respuesta | Cuándo |
|---|---|
| `201` `{ estado: "asignada", folio, prioridad, tecnico }` | Hay técnico disponible |
| `202` `{ estado: "en_revision", folio }` | Ningún técnico cubre ese servicio y zona |
| `400` `{ errores: [...] }` | Faltan campos o son inválidos |

Ejemplo:

```bash
curl -X POST http://localhost:5678/webhook/fixya/solicitud \
  -H 'Content-Type: application/json' \
  -d '{"nombre":"Juan Pérez","telefono":"5512345678","servicio":"plomeria","zona":"cdmx-centro","descripcion":"Hay una fuga en el baño"}'
```

### Pendiente para producción

- La lista de técnicos está fija en el nodo "Validar y asignar técnico". Hay que reemplazarla por una consulta a la base de datos de FixYa.
- Los nodos de WhatsApp y Telegram vienen desactivados. Para activarlos:
  - WhatsApp: pon tu `PHONE_NUMBER_ID` y agrega una credencial Bearer con el token de WhatsApp Cloud API.
  - Telegram: pon el token del bot y el `chat_id` del equipo.
