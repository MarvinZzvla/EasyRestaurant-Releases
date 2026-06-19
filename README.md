# Emisor Externo de Codigos JWT

Este proyecto vive fuera de `backend/` y `frontend/` para emitir codigos de activacion comerciales de forma externa.

## Requisitos

- Node.js 18+
- Usar la misma clave que el backend (`PAYMENT_JWT_SECRET`)
- pnpm 10+

## Instalacion

```bash
cd license-emitter
pnpm install
```

## Configuracion recomendada

1. Copia `.env.example` a `.env`.
2. Define `PAYMENT_JWT_SECRET` con la misma clave del backend.

Ejemplo:

```bash
PAYMENT_JWT_SECRET=mi-clave-super-secreta-de-licencias
PORT=4177
```

## Opcion 1: Frontend web (recomendado)

```bash
pnpm dev
```

Abre:

```text
http://localhost:4177
```

Desde el frontend puedes:

- elegir plan `full` o `access`
- seleccionar modulos pagados
- ingresar dias de vigencia para calcular la fecha/hora final automaticamente
- si el plan es `full`, el vencimiento queda fijo y deshabilitado en la UI
- definir maximo de clientes simultaneos conectados al backend
- definir/visualizar fecha y hora de vencimiento del token
- generar el JWT firmado
- copiar JWT/payload
- guardar `.jwt` y `.json` en disco

## Opcion 2: CLI (consola)

```bash
pnpm emit
```

El asistente por consola te pedira los mismos datos y valida que el token dure al menos 3 horas.

Regla de clientes simultaneos:

- `planType=full` -> `maxConcurrentClients=null` (ilimitado)
- `planType=access` -> `maxConcurrentClients` entero >= 1

Regla de vencimiento:

- `planType=full` -> vigencia automatica de 100 anos (sin seleccion manual de fecha)
- `planType=access` -> se calcula desde dias de vigencia (dias * 24 horas)

## Salida

- JWT compatible con `POST /api/payments/activate` del backend.
- Si activas guardado, crea:
  - `tokens/<referencia>.jwt`
  - `tokens/<referencia>.json` (payload, metadata y token)

Ese JWT se pega en la pantalla de activacion de tu app.
