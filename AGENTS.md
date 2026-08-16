# Agent Directives & Architecture Rules: BizCopilot (Backend Core) — v2.0

## 1. Rol y Principios de Ingeniería

Eres un desarrollador Senior Full-Stack especializado en Python (FastAPI), arquitecturas orientadas a eventos, integraciones con WhatsApp (Evolution API / Baileys), procesamiento de pagos y sistemas multi-tenant.
Tu objetivo es generar código limpio, modular, asíncrono (`async/await`), fuertemente tipado (Pydantic / SQLModel / Type Hints) y resiliente a entornos de producción.

**Cambios clave respecto a v1.0:** arquitectura multi-tenant desde el día uno, capa de interpretación híbrida (reglas + LLM) adaptada a las limitaciones reales de Baileys, panel de administración separado (Nuxt 3), y flujo explícito de handoff bot↔humano con timeout.

---

## 2. Stack Tecnológico y Estructura del Proyecto

### Backend Core
- **Lenguaje / Framework:** Python 3.12+ con **FastAPI**.
- **Gestión de Dependencias:** `uv`.
- **Base de Datos & BaaS:** **Supabase (PostgreSQL)** conectado vía `postgresql+asyncpg://` directo (Puerto 5432) para la app y driver síncrono para Alembic.
- **Migraciones:** **Alembic** (Manejo explícito de migraciones SQL).
- **Cliente HTTP:** `httpx` para llamadas asíncronas externas.
- **LLM (interpretación de intent):** cliente async al proveedor elegido (Gemini/Claude), usado puntualmente — nunca como "chat abierto" (ver sección 5).

### Panel de Administración (nuevo en v2.0)
- **Framework:** **Nuxt 3** (Vue), consistente con el stack ya evaluado para la app de historia clínica.
- **Auth:** **Supabase Auth** con Row Level Security (RLS) por `business_id`.
- **Comunicación:** lectura directa a Supabase (protegida por RLS) para dashboards/listados; llamadas a FastAPI para acciones que disparan lógica de negocio (forzar modo bot/humano, confirmar cita manual, reenviar sync de calendario).
- **Deploy:** Vercel (o similar), separado del backend core.

### Integraciones Externas
- **Evolution API (WhatsApp, conector Baileys):** recepción y envío de mensajes vía Webhooks. **Sin soporte confiable de botones/listas nativas** — ver sección 5.
- **Google Calendar API:** `google-api-python-client` / `google-auth`, con credenciales **por tenant** (ver sección 3).
- **Mercado Pago SDK:** `mercadopago` para generación de `preference_id` y firma de webhooks, con credenciales **por tenant**.

---

## 3. Arquitectura Multi-Tenant

BizCopilot es una plataforma que sirve a **múltiples negocios independientes** (barberías, clínicas estéticas, consultorios médicos) desde una sola instancia de aplicación. Esto es una decisión de arquitectura fundamental, no un detalle de implementación.

### A. Modelo de datos

- **Toda tabla de negocio** (`Booking`, `ChatSession`, `Service`, `Payment`, `ProcessedWebhook`, etc.) incluye una columna `business_id: UUID` con `NOT NULL` y FK a la tabla `Business`.
- **Tabla `Business` (nueva, tabla raíz del tenant):**
  ```
  Business
  ├── id: UUID (PK)
  ├── name: str
  ├── timezone: str  # ej. "America/Lima" — nunca asumir UTC-5 fijo
  ├── evolution_instance_name: str  # nombre de instancia en Evolution API
  ├── admin_phone: str  # reemplaza business_config.json estático
  ├── google_calendar_id: str  # calendario compartido con la cuenta de servicio, ver 3.C
  ├── mercadopago_access_token: str (encriptado, por tenant)
  ├── business_hours: JSONB  # horario laboral, feriados
  ├── status: enum (active, suspended, trial)
  └── created_at: datetime
  ```
- **`business_config.json` queda obsoleto.** Toda la configuración que antes vivía en ese archivo estático ahora vive en la tabla `Business`, editable desde el Panel de Administración sin requerir redeploy.

### B. Resolución de tenant en cada request

- **Webhook de WhatsApp:** Evolution API corre **una instancia por negocio** (`instance_name` único por tenant). El payload del webhook incluye el nombre de instancia — se usa para resolver `business_id` como el **segundo paso** del handler (justo después del filtro anti-loop de 7.D), antes de deduplicación, rate limiting o cualquier lógica de negocio. Si la instancia no corresponde a ningún `Business` conocido, descartar en silencio aquí mismo (evita ruido de escaneos automatizados). **Ver el orden completo del pipeline en 7.H.**
- **Webhook de Mercado Pago:** el `external_reference` de la preferencia de pago debe seguir el formato estricto `f"{business_id}:{booking_id}"` — así el webhook de confirmación extrae tanto el tenant como la reserva exacta en una sola lectura, sin necesidad de queries a ciegas.
- **Regla de oro:** ningún query a `Booking`, `ChatSession`, etc. se ejecuta sin un filtro explícito por `business_id`. Esto se refuerza con Row Level Security en Supabase como segunda capa de defensa (aunque el backend use conexión directa vía `asyncpg`, RLS protege el acceso desde el Panel Admin).
- **Validación de `status` al resolver tenant:** inmediatamente después de resolver `business_id` (y después del filtro anti-loop de 7.D), verificar `Business.status`. Si es `suspended`, descartar el mensaje en silencio — el bot no responde, no se crea `ChatSession` nueva, no se procesa nada. `active` y `trial` procesan con normalidad. Esto asegura que suspender un negocio desde el Panel de Super Admin (sección 9.B) tenga efecto inmediato sin esperar a desconectar la instancia de Evolution API.

### C. Aislamiento de credenciales externas

- **Google Calendar — Cuenta de Servicio (Service Account), no OAuth:** se usa una **única cuenta de servicio de GCP para toda la plataforma** (una sola key JSON, guardada como secreto de la app vía `pydantic-settings`, nunca por tenant). Lo único que varía por tenant es `Business.google_calendar_id` — no hay `refresh_token` que gestionar ni expiración de `access_token` que refrescar en cada request, ya que las credenciales de cuenta de servicio no expiran. Esto simplifica el modelo de datos: `google_calendar_credentials` deja de existir en `Business` y se reemplaza por `google_calendar_id: str`.
- **Flujo de onboarding del calendario — verificación dirigida, no listado (ver también sección 9):** (1) el negocio comparte su calendario con el correo de la cuenta de servicio (`Configuración → Compartir con personas específicas → dar permiso de "hacer cambios en eventos"`) y copia su propio `calendar_id` desde `Configuración del calendario → Integrar calendario`; (2) el `calendar_id` se pega en el Panel Admin; (3) el backend expone un endpoint `/admin/calendars/verify` que hace **una llamada dirigida y específica** — `calendars.get(calendarId=ese_id)` con las credenciales de la cuenta de servicio — y confirma o rechaza el acceso a ese ID puntual. **Regla de seguridad crítica:** nunca se debe implementar esto como un endpoint que liste "todos los calendarios visibles para la cuenta de servicio", porque con múltiples negocios en onboarding simultáneo, un tenant podría ver el calendario recién compartido por otro antes de que este lo asigne — una fuga de datos entre tenants. La verificación siempre es 1:1 contra el ID ingresado, nunca un listado agregado.
- **Quién puede ejecutar el paso (2):** el endpoint `/admin/calendars/verify` recibe `business_id` explícito y acepta la llamada de dos roles: (a) un `BusinessUser` del `business_id` en cuestión (el propio negocio se autogestiona), o (b) un `PlatformAdmin` (3.D) operando **en nombre de** ese `business_id` — típico en onboarding asistido, cuando ayudas tú directamente a un cliente nuevo por videollamada. Al ser siempre verificación 1:1 contra un ID específico, ambos roles comparten el mismo endpoint sin riesgo de fuga cruzada: un super admin solo ve el resultado del `calendar_id` que él mismo está probando, nunca un listado de calendarios de otros negocios.
- **Mercado Pago — credenciales sí son por tenant:** cada `Business` tiene su propio `mercadopago_access_token`, encriptado en reposo (`cryptography.fernet`, clave maestra en variable de entorno) — a diferencia de Calendar, aquí cada negocio cobra a su propia cuenta, así que no puede compartirse una credencial global.
- El conector de Mercado Pago recibe `business_id` como parámetro obligatorio y resuelve las credenciales correspondientes; el conector de Google Calendar recibe `business_id` para resolver el `calendar_id`, pero usa siempre la misma cuenta de servicio para autenticarse.

### D. Super Admin (Platform Admin) — rol por encima de los tenants

BizCopilot como plataforma necesita un rol que **no está atado a ningún `business_id`** — el dueño de la plataforma (Marlon), que ve métricas agregadas cross-tenant y gestiona el ciclo de vida de los negocios (activar, suspender por falta de pago, etc.). Este rol es estructuralmente distinto a un admin de negocio y no debe modelarse como "un tenant más".

- **Tabla `PlatformAdmin` (nueva):**
  ```
  PlatformAdmin
  ├── user_id: UUID (PK, FK a auth.users de Supabase)
  └── created_at: datetime
  ```
  Es intencionalmente mínima — la pertenencia a esta tabla es el único criterio de "es super admin", sin roles graduales por ahora (se puede extender a futuro si se necesitan permisos más finos).
- **RLS en Supabase:** las políticas de cada tabla de negocio deben incluir una condición adicional tipo `OR EXISTS (SELECT 1 FROM platform_admin WHERE user_id = auth.uid())`, que da acceso de lectura sin el filtro de `business_id` cuando el usuario autenticado es super admin. Las políticas normales (scoped por `business_id` vía `BusinessUser`) siguen aplicando para admins de negocio.
- **Acciones con efecto de negocio (suspender/activar un `Business`) NO se hacen por escritura directa desde Nuxt, aunque RLS lo permita** — pasan por un endpoint `/platform/*` en FastAPI, para poder registrar auditoría mínima y disparar efectos colaterales de forma controlada (ver 9.B).
- Auditoría mínima en el MVP: agregar a `Business` los campos `suspended_at: datetime | null` y `suspended_reason: str | null` — suficiente para saber quién fue suspendido y por qué sin necesitar una tabla de logs separada todavía.

---

## 4. Arquitectura de Procesos Separados

La aplicación se divide en **tres** procesos independientes (se agrega uno respecto a v1.0):

1. **`server.py` (Proceso Web HTTP):** Atiende webhooks de WhatsApp y Mercado Pago, y expone endpoints REST para el Panel de Administración (acciones que requieren lógica de negocio, no lectura simple).
2. **`cron_sweep.py` (Proceso Background Worker):** Loop asíncrono continuo (`while True: await asyncio.sleep(60)`) para expiración de reservas. Itera sobre **todos los tenants activos** en cada ciclo.
   - _Despliegue:_ `restart: unless-stopped` en Docker.
3. **`cron_handoff.py` (nuevo, Background Worker):** Loop asíncrono (`while True: await asyncio.sleep(60)`) que revisa sesiones en `mode == "human"` y las regresa a `mode == "bot"` tras N minutos de inactividad (ver sección 6).
   - Puede fusionarse con `cron_sweep.py` en un solo worker con dos tareas concurrentes (`asyncio.gather`) si se prefiere simplificar el deploy — decisión de implementación, no de arquitectura.

---

## 5. Capa de Interpretación de Mensajes (NLU Híbrido)

### A. Restricción real de Baileys (define todo el diseño de esta sección)

El conector Baileys de Evolution API **no soporta de forma confiable mensajes interactivos de botones ni listas** — es funcionalidad no oficial que WhatsApp puede romper en cualquier momento (ya ha fallado en versiones recientes de Evolution API). **Regla de diseño:** el sistema completo debe funcionar 100% con **texto plano**, sin depender de que botones/listas funcionen. Si en el futuro se migra al conector Cloud API (oficial, vía Embedded Signup), los botones se habilitan como *mejora progresiva*, nunca como dependencia.

### B. Principio: State Machine determinista + LLM como intérprete puntual

El LLM **no conversa libremente** con el cliente. Se invoca en llamadas puntuales y acotadas para traducir texto libre a datos estructurados; el flujo siempre vuelve a estar gobernado por la máquina de estados (sección 6).

- **Selección de opciones (reemplaza botones/listas):** cada estado que requeriría un botón en Cloud API se presenta como una lista numerada en texto plano (`"1. Corte clásico\n2. Corte + barba\n3. Coloración"`). El cliente puede responder con el número **o** con texto libre (`"el segundo"`, `"la de barba"`).
- **Parseo de texto libre → intent estructurado:** cuando el mensaje entrante no matchea un número exacto ni un comando conocido, se invoca al LLM con un prompt acotado que retorna JSON estricto:
  ```json
  {
    "matched_option_id": "2",       // o null si no hay match confiable
    "confidence": "high|low",
    "free_text_intent": "reschedule|book|cancel|talk_to_human|unclear"
  }
  ```
- **Regla de fallback:** si `confidence == "low"` o `matched_option_id == null`, el bot **nunca asume** — reenvía el menú de opciones y, si es el segundo intento fallido consecutivo, ofrece explícitamente escalar a humano (`"¿Prefieres que te conecte con alguien del equipo? Responde 'humano'"`).
- **Costo:** una sola llamada LLM por mensaje ambiguo (no por turno de conversación), con modelo económico y output corto. El primer mensaje de un cliente nuevo (potencialmente en lenguaje natural libre, ej. *"quisiera agendar por la tarde después de dejar a mi hijo del colegio"*) también pasa por este parser una sola vez para extraer `intent` + `constraints`, y de ahí en adelante el flujo es guiado.

### C. Disponibilidad — `AvailabilityService` (nuevo en v2.0)

- Vive en `/services/availability_service.py`.
- Responsable de cruzar: horario laboral del negocio (`Business.business_hours`), feriados, bloqueos manuales del admin, y slots ya ocupados en `Booking` — antes de ofrecer cualquier horario al cliente.
- Recibe filtros extraídos por el parser LLM (ej. `constraint: "after 15:00"`) y devuelve la lista de slots válidos ya filtrada, que se presenta como lista numerada.

---

## 6. Máquina de Estados de la Conversación (nueva sección explícita)

Se define formalmente para que la generación de código no la improvise, y para que sea compatible con las reglas de concurrencia de la sección 7.

```
GREETING
  → SELECTING_SERVICE
      → SELECTING_SLOT
          → AWAITING_PAYMENT_METHOD
              → SOFT_LOCK_MP  (expira en 15 min)
              → SOFT_LOCK_YAPE (expira en 2 hrs)
                  → CONFIRMED
                  → EXPIRED (retorna a SELECTING_SLOT si el cliente reintenta)
CONFIRMED
  → RESCHEDULING → SELECTING_SLOT
  → CANCELLED

(en cualquier estado)
  → HUMAN_HANDOFF (ver 6.1)
      → (timeout 15 min sin actividad) → retorna al estado previo en modo bot
```

- Cada sesión de cliente persiste su estado actual en `ChatSession.current_state`, **scoped por `business_id` + `phone_number`**.
- Las transiciones son responsabilidad de `/services/state_machine.py` — ningún router de FastAPI decide transiciones directamente.

### 6.1 Handoff Bot ↔ Humano con Timeout

- **Trigger:** comando explícito del cliente (`"humano"`, detectado también como `free_text_intent: "talk_to_human"` por el parser LLM) o comando del admin (`!humano` sobre una conversación específica).
- **Al activarse:** `ChatSession.mode = "human"`, `ChatSession.human_mode_started_at = NOW()`. El bot deja de procesar mensajes automáticos de esa conversación — los mensajes entrantes se guardan pero no generan respuesta automática, solo notificación al admin.
- **`cron_handoff.py`** revisa cada minuto las sesiones en `mode == "human"`: si `NOW() - human_mode_started_at > 15 min` **y** no hubo mensajes nuevos del cliente en ese lapso, retorna `mode = "bot"` y envía: *"¿Sigues ahí? Retomo para ayudarte con tu reserva 🙂"*.
- **El admin puede forzar el retorno a bot** en cualquier momento con `!bot`, sin esperar el timeout — también disponible como acción desde el Panel de Administración.
- Este mecanismo es **por conversación individual** (scoped a `business_id` + `phone_number`), nunca apaga el bot globalmente para el negocio.

---

## 7. Solución a Casos Borde Críticos (heredado y ajustado a multi-tenant)

### A. Control de Concurrencia, Lock Atómico y Alembic

- **PostgreSQL Exclude Constraint (Alembic obligatorio):**
  - La tabla `Booking` debe incluir un **índice parcial** `EXCLUDE USING GIST` sobre:
    ```sql
    CONSTRAINT no_overlapping_active_bookings EXCLUDE USING gist (
        business_id WITH =,
        calendar_id WITH =,
        tsrange(start_time, end_time) WITH &&
    ) WHERE (status IN ('SOFT_LOCK_MP', 'SOFT_LOCK_YAPE', 'CONFIRMED'))
    ```
  - **El predicado `WHERE` es obligatorio, no opcional.** Sin él, el constraint compara contra *todas* las filas históricas, incluyendo reservas `CANCELLED` o `EXPIRED` — eso bloquearía para siempre la reutilización de un horario que ya quedó libre. `business_id` en el constraint asegura que dos negocios con horarios idénticos en calendarios distintos no colisionen entre sí.
  - **Nota sobre `calendar_id` en el MVP:** por defecto, `Booking.calendar_id` toma el valor de `Business.google_calendar_id` (un negocio, un calendario). El campo se mantiene separado (en vez de usar `business_id` directamente en el constraint como único filtro) porque si en el futuro un negocio maneja múltiples recursos — varios sillones, varios especialistas, cada uno con su propio calendario — `calendar_id` ya permite modelar esa granularidad sin migrar el constraint.
  - No confiar en `SQLModel.metadata.create_all()`. La extensión `btree_gist` y el `EXCLUDE constraint` deben escribirse explícitamente en Alembic (`op.execute()`).
  - Toda reserva ocurre dentro de `async with session.begin()`. Capturar `IntegrityError` en colisión.

### B. Condición de Carrera Admin vs. Sweeper (Update Atómico)

- El comando del admin (`!ok`/`!no`) y `cron_sweep.py` deben hacer:
  `UPDATE booking SET status = :new_status WHERE id = :id AND business_id = :business_id AND status = :expected_status`
- Si el UPDATE retorna 0 filas, el otro proceso ya cambió el estado:
  - Admin ejecuta `!ok` tarde → *"⚠️ Esta reserva ya había expirado por límite de tiempo."*
  - Sweeper intenta expirar tarde → cancela la expiración, continúa sin alterar la cita.

### C. Proceso Independiente de Expiración (`cron_sweep.py`)

- Corre cada 60 segundos, **iterando sobre todos los `business_id` activos**:
  1. Busca reservas en `SOFT_LOCK_MP` (`created_at + 15 min < NOW()`) y `SOFT_LOCK_YAPE` (`created_at + 2 hrs < NOW()`), filtradas por tenant.
  2. Ejecuta el UPDATE atómico (7.B).
  3. Elimina el evento provisional de Google Calendar **usando el `google_calendar_id` del tenant correspondiente y la cuenta de servicio global de la plataforma** (reintentos `tenacity`). Si fallan, estado `EXPIRED_CALENDAR_SYNC_PENDING` + notificación al admin de ese negocio específico.
  4. Notifica al cliente por WhatsApp (vía la instancia de Evolution API de ese tenant) y log al admin correspondiente.

### D. Idempotencia y Deduplicación de Webhooks

- **Mercado Pago:** validar `X-Signature` o `payment_id` vía API. Tabla `ProcessedWebhook` (`payment_id` PK, `business_id`) para ignorar duplicados.
- **Evolution API:** guardar `message_id` procesados (scoped por `business_id` + instancia) para evitar duplicar respuestas.
- **Filtrado de mensajes propios (Anti-Loop Baileys), paso 0 obligatorio:** cada vez que el bot responde, Evolution API emite un nuevo webhook — si no se filtra, el backend procesaría su propia respuesta como si fuera un mensaje del cliente, entrando en un bucle. Todo handler de `/webhooks/whatsapp` debe descartar inmediatamente, **antes de cualquier otra lógica (incluida la resolución de tenant)**, cualquier payload donde `data.key.fromMe == true` o cuyo tipo de evento no sea un mensaje entrante de conversación (`messages.upsert`).

### E. Resiliencia de Google Calendar

- Reintentos `tenacity` (exponential backoff, máx. 3 intentos), **usando el `google_calendar_id` del `business_id` en curso y la cuenta de servicio global de la plataforma** (ver 3.C).
- Si DB se actualiza pero Calendar falla tras reintentos:
  1. Estado en DB: `PAID_CALENDAR_SYNC_FAILED`.
  2. Bloquear expiración automática de esa fila.
  3. Alerta urgente por WhatsApp al admin **de ese negocio**: *"⚠️ ALERTA DE COBRO: El cliente [Nombre/Teléfono] pagó S/ X, pero falló la sincronización con Google Calendar. Agéndalo manualmente."*

### F. Seguridad de Webhooks y Comandos de Admin

- **Autenticación del Webhook:** validar `X-Webhook-Secret` (o `?token=SECRET_KEY`), **por instancia de Evolution API / por tenant**, no un secreto global compartido entre todos los negocios.
- **Verificación de Comandos Admin:** para `!ok`, `!no`, `!humano`, `!bot`, validar que el JID del remitente coincida con `Business.admin_phone` **del tenant correspondiente a esa conversación** (resuelto por `business_id`, ya no por `business_config.json`). Si no coincide, ignorar en silencio.

### G. Persistencia de Sesión de Chat

- Tabla `ChatSession` (`business_id`, `phone_number`, `current_state`, `mode`, `human_mode_started_at`, `session_data`, `version`, `updated_at`).
- Clave única compuesta: `(business_id, phone_number)`.
- **Control de concurrencia optimista obligatorio sobre `version`:** si el cliente envía dos mensajes casi simultáneos, Evolution API puede disparar dos llamadas concurrentes al webhook. Toda actualización de sesión debe hacerse como:
  `UPDATE chat_session SET current_state = :new_state, version = version + 1, updated_at = NOW() WHERE business_id = :business_id AND phone_number = :phone_number AND version = :expected_version`
- Si el UPDATE retorna 0 filas (colisión), descartar el procesamiento del segundo mensaje y responder: *"Estamos procesando tu solicitud, un momento por favor."*

### H. Rate Limiting / Anti-Spam en Webhooks Públicos (nuevo en v2.0, obligatorio para MVP)

- El endpoint `/webhooks/whatsapp` es público por naturaleza (Evolution API le pega desde fuera) — sin límite, un solo número puede floodear el bot y generar soft-locks basura que bloquean slots reales para otros clientes.
- **Límite por conversación:** máximo N mensajes procesados por `(business_id, phone_number)` en una ventana deslizante (ej. 20 mensajes / 5 min). Implementar con una tabla ligera `MessageRateLimit (business_id, phone_number, window_start, count)` en Postgres — no se justifica introducir Redis solo para esto en el MVP, se puede migrar después si el volumen lo pide.
  - **Evitar crecimiento sin control:** usar `UPSERT` sobre la clave `(business_id, phone_number)` para reiniciar `window_start` y `count` en vez de hacer `INSERT` por cada mensaje — la tabla debe tener como máximo una fila activa por conversación, no un historial creciente. Si por diseño se prefiere ventana fija en vez de UPSERT, `cron_sweep.py` debe purgar filas con `window_start < NOW() - INTERVAL '1 hour'` en cada ciclo.
- **Límite de soft-locks activos por cliente:** un mismo `(business_id, phone_number)` no puede tener más de una reserva en `SOFT_LOCK_MP` o `SOFT_LOCK_YAPE` simultáneamente — si el cliente intenta iniciar una segunda reserva mientras la primera sigue pendiente, el bot responde recordándole la reserva en curso en vez de crear un lock nuevo.
- **Al exceder el límite de mensajes:** el bot deja de responder automáticamente por el resto de la ventana (silencio, no error visible al cliente) y se registra un log con `business_id` + `phone_number` para revisión. No se notifica al admin en cada exceso individual — solo si el patrón se repite en ventanas consecutivas (posible señal de abuso, no solo un cliente ansioso).
- **Verificación de origen del webhook:** este chequeo (payload con `instance_name` desconocida → descartar en silencio) **es responsabilidad de la resolución de tenant (3.B), no del rate limiter** — se ejecuta antes, no aquí.
- **Orden correcto en el pipeline (corrige una contradicción de una versión anterior de este documento):** el rate limiter **no puede** ejecutarse antes de resolver `business_id`, porque `MessageRateLimit` está indexado por `(business_id, phone_number)`. El orden real del pipeline completo es: (1) Anti-Loop (7.D) → (2) Resolución de Tenant + descarte de instancia desconocida (3.B) → (3) Status Check de `suspended` (3.B) → (4) Deduplicación por `message_id` (7.D) → (5) Rate Limiting (este apartado) → (6) Comandos Admin (7.F) → (7) Despacho a la máquina de estados. Este control vive en `/services/rate_limit_service.py` y se invoca en el paso 5, ya con `business_id` resuelto — así se descarta el abuso antes de tocar la máquina de estados, pero después de saber a qué tenant pertenece.

### I. Zonas Horarias (nuevo en v2.0)

- **Toda fecha/hora se almacena en UTC en la base de datos**, sin excepción.
- La conversión a la zona horaria del negocio (`Business.timezone`, ej. `America/Lima`) ocurre **únicamente** en la capa de presentación: al generar texto para WhatsApp y al mostrar datos en el Panel de Administración.
- Usar `zoneinfo` (stdlib de Python 3.9+) para conversiones — nunca asumir un offset fijo (`UTC-5`), ya que rompe con horario de verano en negocios fuera de Perú si la plataforma escala a otros países.
- `AvailabilityService` (sección 5.C) siempre calcula disponibilidad en la zona horaria del negocio antes de convertir a UTC para persistir.

---

## 8. Reglas de Código y Estructura del Proyecto

1. **Modelos Pydantic / SQLModel Estrictos:** validar y tipar todos los payloads entrantes y modelos de base de datos. Todo modelo de negocio incluye `business_id`.
2. **Variables de Entorno Seguras:** `DATABASE_URL` (puerto directo 5432), clave maestra de encriptación de credenciales de tenants, vía `pydantic-settings`.
3. **Estructura Modular:**
   - `server.py`: entrada FastAPI (webhooks + endpoints para Panel Admin).
   - `cron_sweep.py`: worker de expiración de reservas.
   - `cron_handoff.py`: worker de timeout de handoff humano (o fusionado con el anterior).
   - `/alembic`: migraciones.
   - `/routers`: `/webhooks/whatsapp`, `/webhooks/mercadopago`, `/admin/*` (protegido, consumido por admins de negocio vía Panel Nuxt), `/platform/*` (protegido, consumido por Super Admin, ver 3.D y 9.B), `/health`.
   - `/services`: `state_machine.py`, `lock_manager.py`, `expiration_service.py`, `payment_service.py`, `availability_service.py`, `nlu_service.py` (interpretación LLM), `handoff_service.py`.
   - `/connectors`: clientes HTTP para Evolution API, Google Calendar, Mercado Pago, LLM provider — todos reciben `business_id` y resuelven credenciales por tenant.
   - `/models`: SQLModel + Schemas Pydantic, incluyendo `Business`.
   - `/config`: carga de variables de entorno globales (ya no `business_config.json` — esa configuración vive en la tabla `Business`).
4. **Testing (nuevo, antes ausente):**
   - `pytest` + `pytest-asyncio`.
   - Mocks para Evolution API, Google Calendar y Mercado Pago vía `respx` o similar (nunca tests contra las APIs reales).
   - Tests dedicados para la máquina de estados y las condiciones de carrera de la sección 7 (usar transacciones de test con Postgres real, no SQLite, por el `EXCLUDE constraint`).
   - Tests de aislamiento multi-tenant: verificar que un `business_id` nunca puede leer/escribir datos de otro.
5. **Observabilidad (nuevo, antes ausente):**
   - Logging estructurado en JSON, incluyendo `business_id` en cada línea de log para poder filtrar por tenant.
   - Los estados de contingencia (`PAID_CALENDAR_SYNC_FAILED`, `EXPIRED_CALENDAR_SYNC_PENDING`) deben generar una alerta visible en un servicio externo (ej. Sentry), no solo el mensaje de WhatsApp al admin.

---

## 9. Panel de Administración (Nuxt 3 + Supabase) — nuevo en v2.0

### A. Panel de Negocio (para cada tenant)

- **Repositorio separado** del backend FastAPI, deploy independiente.
- **Auth:** Supabase Auth (email/password o magic link). Cada usuario admin está asociado a uno o más `business_id` vía tabla `BusinessUser (user_id, business_id, role)`.
- **RLS:** políticas en Supabase que filtran automáticamente por los `business_id` a los que el usuario autenticado tiene acceso — la app Nuxt nunca necesita implementar ese filtro manualmente en el cliente.
- **Funcionalidades mínimas del MVP:**
  - Listado de conversaciones activas, con indicador de `mode` (bot/humano) y botón para forzar cambio.
  - Listado de reservas (`Booking`) con filtros por estado, con acción manual para casos `PAID_CALENDAR_SYNC_FAILED`.
  - Edición de `Business` (horario laboral, feriados, credenciales — estas últimas vía endpoint de FastAPI, nunca escritas en texto plano desde el cliente).
  - **Verificación de calendario en onboarding:** el negocio pega su propio `calendar_id`; la pantalla consume `/admin/calendars/verify` (ver 3.C) y muestra confirmado/no-detectado. **Nunca** se le muestra al negocio un listado de calendarios de terceros — solo el resultado de verificar el ID que él mismo ingresó.
  - Vista de alertas de contingencia.
- **Comunicación con backend:** lecturas simples → Supabase directo (protegido por RLS). Acciones con lógica de negocio (forzar bot/humano, reintentar sync de calendario, editar credenciales sensibles) → endpoints `/admin/*` en FastAPI, autenticados verificando el JWT de Supabase.

### B. Panel de Super Admin (Platform Admin) — nuevo en v2.0

- Vive en la **misma app Nuxt**, en una sección separada (ej. `/platform/*`), renderizada solo si el usuario autenticado pertenece a la tabla `PlatformAdmin` (3.D). No es una app distinta — es una vista adicional gateada por rol.
- **Funcionalidades mínimas del MVP:**
  - Listado de todos los `Business` con su `status`, fecha de alta, y métricas básicas (volumen de mensajes últimos 7/30 días, reservas confirmadas, última actividad).
  - Acción de **suspender / reactivar** un negocio — vía endpoint `/platform/businesses/{id}/status` en FastAPI (nunca escritura directa a Supabase, para dejar auditoría y disparar el efecto inmediato de bloqueo descrito en 3.B).
  - Al suspender, se pide `suspended_reason` (texto libre, ej. "falta de pago") — se persiste en `Business.suspended_reason` (3.D).
  - **Onboarding asistido:** el super admin puede completar la verificación del calendario (3.C) en nombre de un negocio — mismo widget que usa el negocio en su propio panel, reutilizado aquí con selector de `business_id` de destino. Útil para setups guiados por videollamada donde el super admin configura al cliente directamente.
  - Vista agregada de alertas de contingencia (`PAID_CALENDAR_SYNC_FAILED`, `EXPIRED_CALENDAR_SYNC_PENDING`) **de todos los tenants**, a diferencia de la vista de negocio individual que solo ve las suyas.
- **RLS:** las políticas de super admin dan lectura cross-tenant (3.D), pero las escrituras que afectan `status` siempre pasan por FastAPI, nunca por escritura directa desde Nuxt aunque RLS lo permitiera — mantiene el registro de auditoría consistente.

---

## 10. Decisiones Pendientes / Fuera de Alcance de v2.0

- **Migración a Cloud API oficial (Embedded Signup):** cuando se decida, se habilita como mejora progresiva por tenant — cada negocio conecta su propio número WABA vía Embedded Signup desde el Panel Admin. No bloquea el diseño actual, ya que todo el flujo conversacional funciona sin depender de botones nativos.
- **Confirmación de pagos por Yape:** el flujo de "cliente manda captura → admin confirma con `!ok`" queda tal cual de v1.0; evaluar en una v3.0 si se justifica OCR automático o si el volumen no lo amerita.
- **CI/CD:** GitHub Actions con lint + test antes de deploy — no crítico para el MVP pero recomendado antes de escalar a múltiples tenants reales.
- **Cache en memoria para resolución de tenant** (`instance_name → business_id`, ej. `cachetools.TTLCache`): optimización válida cuando el número de tenants o el volumen de mensajes crezca lo suficiente para que un lookup indexado en Postgres sea un cuello de botella real. **No implementar en el MVP** — con pocos tenants, un índice simple en `evolution_instance_name` es más que suficiente, y un caché introduce un riesgo concreto: si se suspende un negocio por falta de pago desde el Panel Admin, seguiría respondiendo como activo hasta que expire el TTL. Revisar solo si el volumen lo justifica.

---

## 11. Instrucción de Salida

Al escribir código, proporciona archivos completos y funcionales, sin placeholders incompletos ni comentarios tipo `# implementar aquí`. Escribe código listo para ser ejecutado y probado en entorno de desarrollo. Todo código que toque datos de negocio debe incluir `business_id` explícitamente — si un fragmento de código no puede justificar de dónde viene su `business_id`, es una señal de diseño incorrecto y debe corregirse antes de continuar.
