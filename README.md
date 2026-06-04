# WhatServices-api-whatsApp

Microservicio de WhatsApp para la plataforma **WhatServices**, basado en [Evolution API](https://github.com/EvolutionAPI/evolution-api).

## Stack

- **Node.js 20** + **TypeScript**
- **Prisma** ORM
- **PostgreSQL** (persistencia)
- **Redis** (caché / sesiones)
- Deploy en **Railway** vía Dockerfile

## Variables de entorno críticas

| Variable | Descripción |
|----------|-------------|
| `SERVER_PORT` | Puerto del servicio (8080) |
| `SERVER_URL` | URL pública del servicio (dominio Railway) |
| `DATABASE_PROVIDER` | Motor de base de datos (`postgresql`) |
| `DATABASE_CONNECTION_URI` | Connection string de PostgreSQL |
| `DATABASE_CONNECTION_CLIENT_NAME` | Nombre lógico del cliente de BD |
| `CACHE_REDIS_ENABLED` | Habilita caché Redis (`true`) |
| `CACHE_REDIS_URI` | Connection string de Redis |
| `AUTHENTICATION_API_KEY` | API key global para autenticar peticiones |
| `CONFIG_SESSION_PHONE_CLIENT` | Nombre que aparece en el dispositivo vinculado |
| `CORS_ORIGIN` | Orígenes permitidos para CORS |
| `LOG_LEVEL` | Niveles de log activos |

> El listado completo de variables está en `.env.example`.

## Despliegue en Railway

1. Crea un proyecto en Railway y añade los plugins **PostgreSQL** y **Redis** en el mismo proyecto.
2. Conecta este repositorio como nuevo servicio (build por `Dockerfile`).
3. Carga las variables de entorno (ver `.env.example`). Usa referencias:
   - `DATABASE_CONNECTION_URI=${{ Postgres.DATABASE_URL }}`
   - `CACHE_REDIS_URI=${{ Redis.REDIS_URL }}`
4. Genera y coloca una `AUTHENTICATION_API_KEY` segura.
5. Tras el primer deploy, copia el dominio asignado y actualiza `SERVER_URL`.

> ⚠️ Requiere **PostgreSQL** y **Redis** corriendo en el mismo proyecto Railway.

## Ejemplos de uso (curl)

Reemplaza `$URL` por tu `SERVER_URL` y `$APIKEY` por tu `AUTHENTICATION_API_KEY`.

### Crear instancia

```bash
curl -X POST "$URL/instance/create" \
  -H "apikey: $APIKEY" \
  -H "Content-Type: application/json" \
  -d '{
    "instanceName": "whatservices-bot",
    "qrcode": true,
    "integration": "WHATSAPP-BAILEYS"
  }'
```

### Obtener QR (conectar)

```bash
curl -X GET "$URL/instance/connect/whatservices-bot" \
  -H "apikey: $APIKEY"
```

### Enviar mensaje de texto

```bash
curl -X POST "$URL/message/sendText/whatservices-bot" \
  -H "apikey: $APIKEY" \
  -H "Content-Type: application/json" \
  -d '{
    "number": "521234567890",
    "text": "Hola desde WhatServices 👋"
  }'
```

## Desarrollo local

```bash
cp .env.example .env   # completa los valores
npm install
npm run db:deploy
npm run dev:server
```
