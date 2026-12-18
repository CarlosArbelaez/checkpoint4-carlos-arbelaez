# Checkpoint 4 · Integraciones avanzadas (CoderHouse · Automatización con agentes)

**Alumno:** Carlos Arbeláez
**Archivo del workflow:** [`checkpoint4_carlos_arbelaez.json`](./checkpoint4_carlos_arbelaez.json) (exportado desde n8n con *Workflow › Download*)

Este workflow continúa mi proyecto integrador: parte del **Manager con memoria del Módulo 3** (router de intención, Workers 1 y 2, memoria por Session_ID en Google Sheets y resumen automático) y le suma **tres integraciones reales conectadas por OAuth2**.

## Credenciales activas en n8n

![Credenciales activas en n8n: HubSpot, Gmail y Slack](./credenciales_n8n.png)

| Rol | Herramienta | Credencial en n8n | Operaciones que usa el flujo (mínimo privilegio) |
|---|---|---|---|
| CRM | HubSpot | HubSpot OAuth2 | `Contact › Search` (lee solo email, nombre, apellido y estado del lead) y `Contact › Create or Update` (escribe solo nombre, apellido, etapa y estado del lead) |
| Casilla de correo | Gmail | Gmail OAuth2 | `Trigger` (lee solo INBOX, no leídos, sin descargar adjuntos), `Draft › Create` y `Message › Mark as read`. **Ningún nodo le envía correos al cliente (el único envío es el log interno del M3, que va a mi propia casilla)** |
| Canal del equipo | Slack | Slack OAuth2 | `Message › Post` en un solo canal: `#leads-ventas` |

## Cómo funciona

```
[Gmail Trigger: email entrante]
        │
        ▼
① [IF · ¿Es auto-reply / no-reply?] ── Sí ─▶ (Stop: corta el bucle infinito)
        │ No
        ▼
④ [Set · limpiar payload] → [IF · ¿Payload válido?] ── No ─▶ (Descartar: evita el Error 400)
        │ Sí
        ▼
   [Cerebro del M3: memoria por email + Router IA + Workers + Agente principal con Gemini]
        │
        ▼
   [Set · payload CRM (mínimo viable)]
        │
        ▼
② [HubSpot · Look up contacto por email]
   ┌────┴─────┐
   Sí          No
   ▼            ▼
[Update]    [Create contacto]          (el Look up evita el Error 409)
        │
        ▼
③ [Gmail · Create Draft (HITL)]  → borrador en el mismo hilo, un humano revisa y envía
        │
        ▼
   [Gmail · marcar como procesado] → ⑤ [Set · payload mínimo] → [Slack · aviso a #leads-ventas]
```

El **Chat Trigger del M3 sigue funcionando**: si el mensaje entra por el chat, el flujo responde como antes y no toca el CRM ni Gmail.

## Guardrails que pide la rúbrica

| # | Nodo | Qué resuelve |
|---|---|---|
| ① | `① IF · ¿Es auto-reply / no-reply?` | Va inmediatamente después del trigger. Condición OR (sin distinguir mayúsculas): asunto con *Auto-reply, Automatic reply, Respuesta automática, Out of office, Fuera de la oficina, Undeliverable, Delivery Status Notification*, remitente con *no-reply / noreply / mailer-daemon / postmaster*, o header `Auto-Submitted`. También ignora los logs del propio flujo (`[Manager Leads`). Si coincide, termina en un nodo Stop: **no hay bucle infinito de auto-respuestas**. |
| ② | `② HubSpot · Look up contacto por email` + `② IF · ¿El contacto ya existe?` | Busca el contacto por email **antes** de escribir. Si existe, solo actualiza el estado del lead; si no, lo crea. **Evita el Error 409** (contacto duplicado). |
| ③ | `③ Gmail · Create Draft (HITL)` | La respuesta de la IA se guarda como **borrador** en el hilo original. No existe ningún nodo *Send*: el envío final siempre lo aprueba un humano (**Human-in-the-loop**). |
| ④ | `④ Set · limpiar payload del email` + `④ IF · ¿Payload válido?` | Deja solo email, nombre, asunto y cuerpo en texto plano (máx. 3.000 caracteres), sin HTML, headers ni binarios. Valida que el email tenga formato correcto y que el cuerpo no esté vacío. **Evita el Error 400**. |
| ⑤ | `⑤ Set · payload mínimo para Slack` | Antes de Slack se envían solo 6 campos (remitente, asunto, intención, acción en el CRM, estado e id del borrador). Nada de cuerpos largos ni adjuntos. |

Además, el trigger filtra `-from:me` y el email se marca como leído al final, así el mismo correo no se procesa dos veces.

## Casos de prueba (test de regresión manual)

| Caso | Resultado esperado |
|---|---|
| Email con asunto "Respuesta automática: fuera de la oficina" | Se detiene en `Stop · auto-reply ignorado`. No se crea nada. |
| Email de un remitente nuevo pidiendo una cotización | Se crea el contacto en HubSpot, queda un borrador en Gmail y llega el aviso a `#leads-ventas`. |
| El mismo remitente vuelve a escribir | El Look up lo encuentra y va por **Update**: no se duplica el contacto. |
| Mensaje por el Chat Trigger | Responde igual que en el M3 y no toca el CRM. |

## Cómo importarlo

1. En n8n: **Workflows › ⋯ › Import from File** y elegir `checkpoint4_carlos_arbelaez.json`.
2. Asignar las credenciales de HubSpot, Gmail, Slack, Google Sheets y Gemini en los nodos que lo pidan.
3. Crear el canal `#leads-ventas` en Slack (o cambiar el nombre en el último nodo).
