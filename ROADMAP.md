# Roadmap de Implementación: BizCopilot Core (v2.0)

Este documento define la ruta de ejecución secuencial para construir el backend de **BizCopilot**, sus workers en background y la integración con el Panel de Administración en Nuxt 3. Alineado con `agents_v2.md`.

```
Fases de Desarrollo:
[0. Setup] ➔ [1. DB & Migraciones] ➔ [2. Conectores] ➔ [3. Servicios Core]
           ➔ [4. WhatsApp Pipeline] ➔ [5. Pagos MP/Yape] ➔ [6. Background Workers]
           ➔ [7. Endpoints Admin] ➔ [8. Frontend Nuxt] ➔ [9. QA & Testing] ➔ [10. Deploy]
```

---

## Fase 0: Setup del Entorno y Configuración Base
**Objetivo:** Inicializar el repositorio con control de dependencias moderno, variables de entorno fuertemente tipadas y estructura base.

- [ ] **0.1 Inicialización con `uv`:**
  - Configurar proyecto en Python 3.12+ con `uv init`.
  - Instalar dependencias base: `fastapi`, `uvicorn`, `sqlmodel`, `asyncpg`, `psycopg2-binary` (para Alembic), `alembic`, `pydantic-settings`, `httpx`, `cryptography`, `google-api-python-client`, `google-auth`, `mercadopago`, `tenacity`.
- [ ] **0.2 Configuración Global y Secretos (`/config/settings.py`):**
  - Implementar clase `Settings` con `pydantic-settings`.
  - Cargar `DATABASE_URL` (directo 5432), `MASTER_ENCRYPTION_KEY` (Fernet), credenciales JSON de la Google Service Account, API Keys de LLM (Gemini/Claude) y Sentry DSN.
- [ ] **0.3 Configuración de Logging Estructurado:**
  - Setup de logging en formato JSON que inyecte `business_id` en el contexto de cada log.

---

## Fase 1: Capa de Datos, Modelos y Migraciones (PostgreSQL / Alembic)
**Objetivo:** Construir el modelo multi-tenant en Supabase y blindar la base de datos contra reservas duplicadas a nivel de motor.

- [ ] **1.1 Modelos de Datos SQLModel (`/models/`):**
  - `Business`: `id` (UUID), `name`, `timezone`, `evolution_instance_name`, `admin_phone`, `google_calendar_id`, `mercadopago_access_token` (cifrado), `business_hours` (JSONB), `status` (enum: `active`, `suspended`, `trial`), `suspended_at`, `suspended_reason`, **`created_at`** (necesario para la métrica "fecha de alta" del panel de Super Admin, ver Fase 7.3).
  - `PlatformAdmin`: `user_id` (UUID, PK, FK a `auth.users`), `created_at`.
  - `BusinessUser`: `user_id`, `business_id`, `role`.
  - `Service`: `id`, `business_id`, `name`, `duration_minutes`, `price`.
  - `Booking`: `id`, `business_id`, `calendar_id`, `service_id`, `customer_phone`, `customer_name`, `start_time` (UTC), `end_time` (UTC), `status` (enum), `google_event_id`, `created_at`.
  - `ChatSession`: `business_id`, `phone_number`, `current_state`, `mode`, `human_mode_started_at`, `session_data` (JSONB), `version` (int), `updated_at`.
  - `ProcessedWebhook`: `payment_id` / `message_id`, `business_id`, `processed_at`.
  - `MessageRateLimit`: `business_id`, `phone_number`, `window_start`, `count`.
- [ ] **1.2 Migraciones Alembic (`/alembic/`):**
  - Habilitar extensión PostgreSQL `btree_gist` vía migración.
  - Implementar el constraint de exclusión parcial:
    ```sql
    CONSTRAINT no_overlapping_active_bookings EXCLUDE USING gist (
        business_id WITH =,
        calendar_id WITH =,
        tsrange(start_time, end_time) WITH &&
    ) WHERE (status IN ('SOFT_LOCK_MP', 'SOFT_LOCK_YAPE', 'CONFIRMED'));
    ```
  - Crear índices compuestos: `(business_id, phone_number)` en `ChatSession` y `MessageRateLimit`, e índice en `Business.evolution_instance_name` (crítico — es la primera consulta de todo el pipeline del webhook, ver Fase 4).
- [ ] **1.3 Políticas RLS en Supabase:**
  - Script SQL para habilitar RLS en todas las tablas de negocio.
  - Regla: acceso permitido si `business_id` pertenece al usuario vía `BusinessUser` **OR** si `user_id` existe en `PlatformAdmin`.

---

## Fase 2: Conectores Externos y Cifrado
**Objetivo:** Crear clientes asíncronos desacoplados y seguros para servicios de terceros.

- [ ] **2.1 Módulo de Cifrado (`/services/crypto_service.py`):**
  - Métodos `encrypt_secret(plain_text: str) -> str` y `decrypt_secret(cipher_text: str) -> str` usando `Fernet` y la `MASTER_ENCRYPTION_KEY`.
- [ ] **2.2 Conector Google Calendar (`/connectors/google_calendar.py`):**
  - Instanciar cliente autenticado usando la Cuenta de Servicio (Service Account) global — nunca por tenant.
  - Métodos: `verify_calendar_access(calendar_id: str)` (llamada dirigida `calendars.get`, nunca `calendarList.list()` — ver nota de seguridad en 2.2.1), `create_provisional_event(...)`, `confirm_event(...)`, `delete_event(...)` con reintentos `@retry` de `tenacity` (máx. 3 intentos).
  - **2.2.1 Nota de seguridad:** `verify_calendar_access` es siempre 1:1 contra un `calendar_id` específico que el negocio ya ingresó. Nunca implementar un método que liste todos los calendarios visibles para la cuenta de servicio — con múltiples negocios en onboarding simultáneo, eso filtraría el nombre del calendario de un tenant a otro.
- [ ] **2.3 Conector Evolution API (`/connectors/evolution_api.py`):**
  - Cliente `httpx.AsyncClient` para enviar mensajes de texto plano a WhatsApp usando la instancia (`evolution_instance_name`) del tenant.
- [ ] **2.4 Conector Mercado Pago (`/connectors/mercadopago.py`):**
  - Crear preferencia de pago usando el `mercadopago_access_token` desencriptado de cada tenant, inyectando `external_reference: f"{business_id}:{booking_id}"`.
- [ ] **2.5 Conector LLM NLU (`/connectors/llm.py`):**
  - Cliente async (Gemini/Claude) configurado con temperature=0 y `response_schema` estricto en JSON para parseo de texto ambiguo. Solo interpreta texto — nunca ejecuta ni autoriza acciones (ver 3.4).

---

## Fase 3: Servicios de Dominio y Lógica de Negocio
**Objetivo:** Implementar las reglas de disponibilidad, control de concurrencia y máquina de estados.

- [ ] **3.1 Servicio de Disponibilidad (`/services/availability_service.py`):**
  - Calcular slots libres en la zona horaria del negocio (`zoneinfo.ZoneInfo(Business.timezone)`).
  - Cruzar: `Business.business_hours`, feriados, reservas existentes en `Booking` (slots ocupados/bloqueados) y convertir siempre los límites calculados a UTC para persistencia.
- [ ] **3.2 Servicio de Rate Limiting (`/services/rate_limit_service.py`):**
  - Controlar ventana deslizante (ej. 20 msgs / 5 min) con `UPSERT` en `MessageRateLimit`, **siempre con `business_id` ya resuelto** (ver orden del pipeline en Fase 4.1 — este servicio nunca se invoca antes de conocer el tenant).
  - Validar regla de negocio: impedir más de un soft-lock activo (`SOFT_LOCK_MP` o `SOFT_LOCK_YAPE`) simultáneo para el mismo cliente.
- [ ] **3.3 Máquina de Estados de Conversación (`/services/state_machine.py`):**
  - Implementar transiciones deterministas:
    `GREETING ➔ SELECTING_SERVICE ➔ SELECTING_SLOT ➔ AWAITING_PAYMENT_METHOD ➔ SOFT_LOCK_* ➔ CONFIRMED`.
  - Control de concurrencia optimista sobre `ChatSession.version`:
    `UPDATE chat_session ... WHERE business_id = :b_id AND phone_number = :phone AND version = :expected_version`.
- [ ] **3.4 Servicio NLU Híbrido (`/services/nlu_service.py`):**
  - Intérprete de mensajes entrantes — **responsabilidad limitada a clasificación e interpretación de texto, nunca a autorización:**
    1. Si es número exacto → mapeo directo a la opción del menú.
    2. Si el texto tiene forma de comando admin (empieza con `!ok`, `!no`, `!bot`, `!humano`) → clasificarlo como tal y devolverlo al router; **la validación de que el remitente coincide con `Business.admin_phone` NO vive aquí, vive en el router del webhook (Fase 4.1, Paso 6)** — mantener la verificación de seguridad crítica en un solo lugar explícito, no repartida dentro del servicio de interpretación de lenguaje.
    3. Si es texto libre → invocar parser LLM con schema estructurado.
    4. Fallback de 2da oportunidad para escalar a humano si la confianza es baja dos veces seguidas.

---

## Fase 4: Pipeline del Webhook de WhatsApp
**Objetivo:** Atender webhooks de Evolution API con filtrado estricto en capas y cero loops infinitos.

- [ ] **4.1 Router Webhook WhatsApp (`/routers/webhooks_whatsapp.py`):**
  - **Paso 0 (Anti-Loop Baileys):** Descartar inmediatamente payloads con `data.key.fromMe == true` o eventos ≠ `messages.upsert`.
  - **Paso 1 (Resolución de Tenant):** Buscar `Business` por `evolution_instance_name`. Si no existe ningún tenant con esa instancia, descartar en silencio aquí mismo (evita ruido de escaneos automatizados). **Este paso va antes de deduplicación y rate limiting porque ambos dependen de `business_id` para poder filtrar — corrige un orden inconsistente de una versión anterior de este roadmap.**
  - **Paso 2 (Status Check):** Si `Business.status == 'suspended'`, descartar en silencio (efecto inmediato de la suspensión desde el Panel de Super Admin).
  - **Paso 3 (Deduplicación):** Validar `message_id` contra `ProcessedWebhook`, scoped por `business_id`.
  - **Paso 4 (Anti-Spam):** Ejecutar `rate_limit_service`, scoped por `business_id`.
  - **Paso 5 (Comandos Admin):** Si el remitente coincide con `Business.admin_phone` **y** el mensaje fue clasificado como comando por `nlu_service` (3.4), ejecutar lógica admin (`!ok`, `!no`, `!humano`, `!bot`). Si no coincide el remitente, ignorar en silencio.
  - **Paso 6 (Despacho a State Machine):** Si el chat está en `mode == "human"`, omitir respuesta del bot y solo notificar al admin. Si está en `mode == "bot"`, procesar con la máquina de estados y responder.

---

## Fase 5: Flujo de Pagos y Webhook de Mercado Pago
**Objetivo:** Confirmación transaccional de citas vía webhook e idempotencia bancaria.

- [ ] **5.1 Creación de Soft-Locks y Checkout:**
  - Método para reservar slot con transacción atómica `async with session.begin()` (capturar colisión `IntegrityError` de Postgres).
  - Generar evento provisional en Google Calendar.
  - Si es Mercado Pago: crear preferencia con `external_reference: f"{business_id}:{booking_id}"` y enviar link al cliente.
  - Si es Yape: enviar datos de pago y pasar a `SOFT_LOCK_YAPE`.
- [ ] **5.2 Router Webhook Mercado Pago (`/routers/webhooks_mercadopago.py`):**
  - Deserializar `payment_id` e idempotencia con `ProcessedWebhook`.
  - Consultar pago en la API de MP con el token del tenant.
  - Parsear `external_reference` → extraer `business_id` y `booking_id`.
  - Si status es `approved`:
    - Ejecutar CAS atómico en `Booking`: `UPDATE booking SET status = 'CONFIRMED' WHERE id = :id AND status = 'SOFT_LOCK_MP'`.
    - Confirmar evento en Google Calendar.
    - Notificar al cliente y al negocio por WhatsApp.
- [ ] **5.3 Confirmación Manual Yape (`!ok` / `!no`):**
  - Handler para comando admin: ejecutar CAS sobre `SOFT_LOCK_YAPE`. Si retorna 0 filas, alertar al admin de que la reserva ya expiró.

---

## Fase 6: Background Workers (Sweepers & Cron Jobs)
**Objetivo:** Expirar reservas bloqueadas sin pagar y restaurar sesiones bot tras inactividad.

- [ ] **6.1 Worker de Expiración (dentro de `cron_worker.py` — ver nota de naming en 6.3):**
  - Loop asíncrono continuo (`asyncio.sleep(60)`).
  - Buscar reservas vencidas por tenant (`SOFT_LOCK_MP` > 15 min, `SOFT_LOCK_YAPE` > 2 hrs).
  - Ejecutar CAS: `UPDATE booking SET status = 'EXPIRED' WHERE id = :id AND status = :expected_status`.
  - Si tiene éxito: eliminar evento provisional en Google Calendar con `tenacity`.
  - Si el borrado de Calendar falla tras 3 reintentos: marcar `EXPIRED_CALENDAR_SYNC_PENDING` y alertar por WhatsApp/Sentry.
  - Purgar registros viejos de `MessageRateLimit` (`window_start < NOW() - INTERVAL '1 hour'`) — solo necesario si se optó por ventana fija en vez de `UPSERT` (ver 3.2).
- [ ] **6.2 Worker de Handoff Humano (dentro de `cron_worker.py`):**
  - Loop asíncrono continuo (`asyncio.sleep(60)`).
  - Buscar sesiones en `mode == 'human'` donde `NOW() - human_mode_started_at > 15 min` sin mensajes nuevos.
  - Retornar sesión a `mode = 'bot'` y enviar mensaje WhatsApp de reconexión al cliente.
- [ ] **6.3 Nota de naming (fija una inconsistencia entre versiones previas de este roadmap):**
  - `agents_v2.md` permite fusionar ambos loops en un solo proceso (`asyncio.gather`) como decisión de implementación. Este roadmap adopta esa fusión: **un solo archivo `cron_worker.py`** que corre las dos tareas concurrentes — no usar los nombres `cron_sweep.py` / `cron_handoff.py` como archivos separados, para evitar ambigüedad entre las Fases 6 y 10.

---

## Fase 7: API para Panel de Administración y Super Admin (FastAPI)
**Objetivo:** Exponer endpoints protegidos para acciones con lógica de negocio.

- [ ] **7.1 Middleware de Autenticación Supabase JWT:**
  - Dependencia FastAPI `get_current_user` para validar el JWT y extraer `user_id`.
  - Dependencia `require_platform_admin` para verificar existencia en tabla `PlatformAdmin`.
  - Dependencia `require_business_access(business_id)` para administradores de tenant.
- [ ] **7.2 Router Admin de Negocio (`/routers/admin.py`):**
  - `POST /admin/calendars/verify`: Verificación dirigida 1:1 con `calendars.get(calendarId)`. Acepta la llamada tanto de un `BusinessUser` del tenant como de un `PlatformAdmin` operando en su nombre (ver Fase 8.3).
  - `POST /admin/conversations/{phone}/mode`: Forzar modo bot/humano.
  - `POST /admin/bookings/{id}/retry-sync`: Reintentar sincronización con Google Calendar para reservas en `PAID_CALENDAR_SYNC_FAILED`.
  - `PUT /admin/business/credentials`: Cifrar y actualizar access token de Mercado Pago.
- [ ] **7.3 Router Super Admin (`/routers/platform.py`):**
  - `GET /platform/businesses`: Listado de tenants con `status`, `created_at` y métricas agregadas.
  - `POST /platform/businesses/{id}/status`: Suspender/Reactivar tenant guardando `suspended_reason` y `suspended_at`.
  - `GET /platform/alerts`: Listado cross-tenant de errores de contingencia (`PAID_CALENDAR_SYNC_FAILED`, `EXPIRED_CALENDAR_SYNC_PENDING`).

---

## Fase 8: Panel de Administración (Nuxt 3 + Supabase)
**Objetivo:** Interfaz gráfica para dueños de negocio y panel de control para Super Admin.

- [ ] **8.1 Configuración de Nuxt 3 & Supabase Module:**
  - Repositorio independiente Nuxt 3 con `@nuxtjs/supabase` y Tailwind CSS / UI Library.
  - Configurar lectura directa a Supabase con RLS para dashboards y tablas.
- [ ] **8.2 Vistas de Tenant Admin (`/dashboard/*`):**
  - Listado de conversaciones en vivo (badge Bot/Humano y toggle manual).
  - Calendario / Lista de reservas con filtro por estado.
  - Configuración de negocio (horarios, feriados y wizard de onboarding de Calendar con botón "Verificar acceso").
- [ ] **8.3 Vistas de Super Admin (`/platform/*`):**
  - Gateo de rutas en Nuxt basado en consulta a tabla `PlatformAdmin`.
  - Métricas agregadas de la plataforma (negocios activos, citas totales, volumen, fecha de alta por tenant).
  - Gestión de tenants: tabla con acción de "Suspender/Reactivar" (consumiendo `/platform/businesses/{id}/status`).
  - **Onboarding asistido:** mismo wizard de verificación de calendario de 8.2, reutilizado aquí con un selector de `business_id` de destino — para setups guiados donde el Super Admin configura al cliente directamente (ej. por videollamada).
  - Monitor centralizado de alertas de sincronización de Google Calendar.

---

## Fase 9: QA, Testing y Resiliencia
**Objetivo:** Asegurar aislamiento multi-tenant y tolerancia a fallos de red y concurrencia.

- [ ] **9.1 Suite de Tests (`pytest` + `pytest-asyncio`):**
  - Tests contra PostgreSQL real para validar el `EXCLUDE USING GIST` constraint parcial.
  - Tests de condición de carrera: simular webhook concurrente y validar rechazo optimista en `ChatSession.version`.
  - Tests de carrera Admin `!ok` vs worker de expiración (Compare-and-Swap).
  - Tests de aislamiento multi-tenant: garantizar que Tenant A nunca acceda ni bloquee slots de Tenant B.
  - Test específico de orden del pipeline: confirmar que un mensaje de una instancia desconocida se descarta en el Paso 1 antes de tocar `MessageRateLimit` o `ProcessedWebhook`.
- [ ] **9.2 Mocks de Integración:**
  - Mockear llamadas a Evolution API, Google Calendar y Mercado Pago usando `respx`.

---

## Fase 10: Dockerización y Despliegue en Producción
**Objetivo:** Puesta en marcha con alta disponibilidad y separación de procesos.

- [ ] **10.1 Dockerfile y `docker-compose.yml`:**
  - Multi-stage build en Python 3.12 con `uv`.
  - Definir 2 servicios contenerizados:
    1. `api`: `uvicorn server:app --host 0.0.0.0 --port 8000`.
    2. `worker`: `python cron_worker.py` (ejecuta los loops de expiración y handoff concurrentes con `asyncio.gather`, ver 6.3).
  - Política de reinicio `restart: unless-stopped`.
- [ ] **10.2 Configuración en Producción:**
  - Conectar backend a Supabase en puerto 5432 directo.
  - Desplegar frontend Nuxt 3 en Vercel.
  - Configurar webhooks en Evolution API y Mercado Pago apuntando a la URL pública del backend.
  - Smoke tests en producción con tenants reales en modo `trial`.

---

## Criterios de Aceptación para el MVP (Definition of Done)
1. Ningún query a la base de datos se ejecuta sin filtro por `business_id`.
2. Dos clientes no pueden agendar el mismo slot simultáneamente gracias al constraint `GIST` en Postgres.
3. Un negocio suspendido deja de responder por WhatsApp en el mismo request en que se resuelve su tenant (Paso 2 del pipeline).
4. El bot nunca entra en bucle procesando sus propios mensajes de WhatsApp (`fromMe: true`).
5. El pipeline del webhook resuelve `business_id` antes de tocar cualquier tabla scoped por tenant (`ProcessedWebhook`, `MessageRateLimit`).
6. La falla de red con Google Calendar o Mercado Pago genera estados de contingencia controlados y alertas visibles en Sentry / Panel Admin.
7. Nunca existe un endpoint que liste calendarios de la cuenta de servicio de forma agregada — toda verificación de calendario es 1:1 contra un ID específico.
