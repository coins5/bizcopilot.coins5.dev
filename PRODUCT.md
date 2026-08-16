# Product Specification: BizCopilot (MVP)

## 1. Visión del Producto

BizCopilot es un asistente B2B de atención, agendamiento y cobro de señas automatizado por WhatsApp para negocios locales (barberías, centros de estética, consultorios) y demos de venta B2B. Su objetivo principal es convertir chats en citas confirmadas y cobradas 24/7 sin intervención humana.

---

## 2. Modelos de Operación (Parametrizables)

El comportamiento del producto se adapta según el archivo de configuración del negocio (`business_config.json`):

- **Modo Agendamiento con Seña (`deposit_amount > 0`):** Requiere pago de reserva (vía Mercado Pago o captura Yape/Plin) para confirmar. Implementa **Soft-Lock** en Google Calendar.
- **Modo Agendamiento Libre (`deposit_amount = 0`):** Salta la etapa de cobro. Crea el evento en la agenda de forma inmediata como `"CONFIRMADO"`.

---

## 3. Flujo Principal del Cliente (Happy Path)

1. **Inicio:** El cliente inicia contacto (saludo/enlace).
2. **Selección de Servicio:** El bot muestra la lista de servicios, precios y duración.
3. **Datos Básicos:** El bot solicita **Nombre** del cliente (el número telefónico se extrae automáticamente del JID de WhatsApp).
4. **Selección de Fecha y Hora:**
   - Consulta Google Calendar respetando la zona horaria y horario de atención del negocio.
   - Muestra 3 a 5 slots disponibles más cercanos.
   - Permite al usuario solicitar una fecha/hora específica si las sugeridas no le convienen.
5. **Reserva / Cobro:**
   - Si `deposit_amount > 0`:
     - **Vía Mercado Pago:** Genera link de pago + **Soft-Lock corto (15 min)** en Calendar (`"PENDIENTE MP - [Cliente]"`).
     - **Vía Yape/Plin:** Muestra QR/datos de transferencia + **Soft-Lock corto (15 min)** en Calendar (`"PENDIENTE YAPE - [Cliente]"`) + instruye enviar la captura del comprobante.
   - Si `deposit_amount = 0`: Pasa directo a Confirmación.
6. **Confirmación:**
   - **Mercado Pago:** Confirmación automática vía Webhook -> Cambia evento a `"CONFIRMADO"`.
   - **Yape/Plin:** Al recibir la foto del comprobante, el evento pasa a **Soft-Lock de Validación (extensión de 2 horas)** (`"PENDIENTE VALIDACION - [Cliente]"`) y alerta al Admin. El admin responde `!ok` -> Cambia evento a `"CONFIRMADO"`. Si responde `!no`, elimina el Soft-Lock y notifica al cliente.
   - **Notificación:** El bot envía mensaje de confirmación por WhatsApp con los datos del turno y `location_url`.

---

## 4. Reglas de Negocio y Casos Borde

- **Soft-Lock y Expiración:**
  - **Soft-Lock Pago (15 min):** Si en 15 minutos no se registra pago en MP ni se sube foto de Yape/Plin, el turno provisional se elimina de Google Calendar y el slot se libera.
  - **Soft-Lock Validación Admin (2 horas):** Al subir la foto de Yape/Plin, el conteo de 15 min se congela y se otorga una ventana de 2 horas para que el admin valide el dinero en su app bancaria.
- **Validación Manual Yape/Plin:**
  - El cliente envía la imagen. El bot reenvía la alerta al número del Administrador con los datos de la cita.
  - El admin aprueba respondiendo `!ok` (cambia evento a `"CONFIRMADO"` y notifica cita exitosa) o rechaza respondiendo `!no` (elimina el Soft-Lock y avisa al cliente que el pago no fue verificado).
- **Takeover / Escape a Humano:**
  - **Activadores:** Cliente escribe palabras clave ("humano", "agente", "persona", "hablar con alguien"); el bot falla 3 veces seguidas entendiendo una respuesta; o el administrador envía `!humano`.
  - **Acción:** El bot silencia sus respuestas automáticas en ese chat y envía una alerta al Administrador (_"⚠️ El cliente [Teléfono] requiere atención humana"_).
  - **Reactivación:** El administrador reactiva el bot enviando el comando `!bot`.
- **Cancelaciones / Reprogramaciones (MVP):**
  - Si el cliente solicita cancelar o cambiar de fecha, el bot ejecutará un _Takeover Humano_ inmediato notificando al admin.
- **Capacidad / Agenda:**
  - Limitado a **1 solo calendario de Google** por negocio en la versión MVP.

---

## 5. Métrica de Éxito

- Completar el ciclo de agendamiento y cobro de seña en menos de **90 segundos** de interacción por WhatsApp.
- Onboarding de un nuevo negocio en menos de **5 minutos** (editar `business_config.json` y conectar la cuenta/ID de Google Calendar).

---

## Anexo: Estructura Mínima de `business_config.json`

```json
{
  "business_name": "Barbería Elite",
  "timezone": "America/Lima",
  "currency": "PEN",
  "deposit_amount": 20.0,
  "google_calendar_id": "primary",
  "admin_phone": "51999999999",
  "location_url": "https://maps.google.com/?q=-12.000,-77.000",
  "payment_methods": {
    "mercado_pago_enabled": true,
    "yape_plin_enabled": true,
    "yape_number": "999999999",
    "yape_owner": "Juan Pérez"
  },
  "services": [
    {
      "id": "srv_1",
      "name": "Corte de Cabello",
      "price": 40.0,
      "duration_minutes": 30
    },
    {
      "id": "srv_2",
      "name": "Corte + Barba",
      "price": 60.0,
      "duration_minutes": 50
    }
  ]
}
```
