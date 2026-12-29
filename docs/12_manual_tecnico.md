# Manual técnico — NOC Syslog Inteligente v1.1.0

## 1. Arquitectura

```
Equipos de red ──UDP 514/5514──► Receptor Syslog ─┐
Equipos de red ──cable consola──► Consola real ────┼─► Motor de ingesta ─► Base de datos (Neon / SQLite)
                                                   │        (parser, severidad, deduplicación,
Navegador (dashboard) ◄──HTTP── FastAPI (API) ◄────┘         tormentas, detección de inyección)
                                   │
                                   ├─► Vigilancia de equipos caídos (latido de consola / ping opcional)
                                   ├─► Notificaciones (Telegram / correo / WhatsApp), una cola por canal
                                   └─► Agente auditor ─► Hermes Agent (API local 127.0.0.1:8642)
```

| Capa | Tecnología |
|---|---|
| API y servidor web | Python, FastAPI, Uvicorn |
| Datos | SQLAlchemy 2; PostgreSQL (Neon) o SQLite |
| Interfaz | HTML, CSS y JavaScript sin frameworks |
| Consola real | pyserial (puerto COM) |
| Agente de IA | Hermes Agent (Nous Research) por su API Server compatible con OpenAI |

## 2. Estructura del código

| Ruta | Contenido |
|---|---|
| `backend/app/main.py` | Arranque, routers, middleware de caché y de actividad |
| `backend/app/seguridad.py` | Contraseñas scrypt, sesiones, tabla de permisos por rol (denegar por defecto) |
| `backend/app/ingest.py` / `syslog_parser.py` | Recepción, parser multimarca, deduplicación, tormentas, inyección |
| `backend/app/consola_serial.py` | Consola real: lectura del COM, prompt, `--More--`, logs como eventos, marca por prompt y por logs, reactivación, latido |
| `backend/app/vigilancia.py` | Equipos caídos: evento, incidente, estado, aviso y recuperación; ping opcional |
| `backend/app/puertos.py` | Interfaces: extracción del nombre, lectura de `show/display`, simulados |
| `backend/app/cambios.py` | Catálogo de cambios, validación, respaldo, aplicación, verificación |
| `backend/app/auditor.py` | Sesiones de usuario, hallazgos por reglas, informe con Hermes / Claude / Gemini / reglas |
| `backend/app/notificaciones.py` | Telegram, correo y WhatsApp con filtros; un hilo y una cola por canal |
| `backend/app/routers/` | Endpoints por tema |
| `backend/scripts/` | `init_db`, `crear_admin`, receptor UDP, pruebas (`pruebas_v1`, `pruebas_v11`), respaldo |
| `frontend/` | `index.html`, `app.js`, `herramientas.js`, `puertos.js`, `cambios.js`, `auditor.js`, `styles.css` |

## 3. Tablas principales

`devices`, `syslog_events`, `incidents`, `audit_log`, `users`, `user_sessions`, `notifications`,
`action_proposals`, `puertos` (Fase 10), `cambios_config` (Fase 11), `actividad` e
`informes_auditoria` (Fase 12). Todas las fechas se guardan en UTC.

## 4. Variables de entorno (`.env`, nunca en GitHub)

| Variable | Uso |
|---|---|
| `DATABASE_URL` | PostgreSQL (Neon). Vacía = SQLite en `data/` |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Alertas por Telegram |
| `NOTIF_SEV_TELEGRAM`, `NOTIF_MAX_HORA_TELEGRAM`, `NOTIF_SILENCIO_MIN` | Anti-saturación (sev ≤ 2, 10 por hora, 30 min de silencio) |
| `NOC_LATIDO_SEG` | Segundos de silencio en la consola antes del latido (20; mínimo 10) |
| `NOC_LATIDO_FALLOS` | Latidos seguidos sin respuesta para declarar caído el equipo (2) |
| `NOC_MONITOREO_PING` | `true` activa el ping a los equipos reales (`false`) |
| `NOC_PING_SEG` | Segundos entre rondas de ping (60; mínimo 15) |
| `NOC_PING_FALLOS` | Pings seguidos sin respuesta para declarar caído el equipo (3) |
| `HERMES_API_URL`, `HERMES_API_KEY`, `HERMES_MODELO` | Agente auditor con Hermes Agent |
| `ANTHROPIC_API_KEY` / `GEMINI_API_KEY`, `IA_MODELO` | Alternativas si no hay Hermes |

## 5. Seguridad (resumen)

| Control | Dónde |
|---|---|
| Sesión en cookie HttpOnly; solo el hash del token en la base | `seguridad.py` |
| Roles operador / aprobador / administrador; lo no listado solo lo hace el administrador | `seguridad.PERMISOS` |
| Bloqueo tras 5 fallos en 10 minutos | `routers/auth.py` |
| Logs = datos no confiables; detección de inyección para IA | `ingest.py` |
| Consola de solo lectura, lista permitida, `enable` y `show running-config` bloqueados | `consola_serial.py` |
| Cambios solo del catálogo, aprobados por otra persona, con respaldo y rollback; nunca `write memory` | `cambios.py` |
| El NOC no opera si la marca del prompt no coincide con el equipo elegido | `consola_serial._verificar_marca` |
| El ping valida la IP y la pasa como argumento, nunca dentro de un texto de comando | `vigilancia.hacer_ping` |
| Agente auditor: solo lee; las inyecciones se le ocultan; Hermes solo en `127.0.0.1` con clave | `auditor.py` |
| Toda acción queda en `audit_log` con el usuario real; cada petición en `actividad` | `main.py` |

## 6. Agente auditor (Fase 12)

1. Un middleware guarda cada petición del usuario (método, ruta, filtros, código HTTP); no guarda cuerpos ni cookies.
2. `auditor.analizar()` une `actividad` + `audit_log` y corta en sesiones de LOGIN a LOGOUT
   (detecta sesiones sin cierre, vencidas e intentos fallidos).
3. Reglas fijas asignan riesgo bajo / medio / alto.
4. Hermes redacta el informe con un resumen ya saneado. Si Hermes no responde, el informe se hace por reglas.

## 7. Vigilancia de equipos caídos (v1.1.0)

Un equipo apagado no puede enviar un log que diga "me apagué", así que el NOC le pregunta.

| Vía | Cómo funciona | Cuándo lo declara caído |
|---|---|---|
| Latido de consola (`consola_serial._vigia`) | Tras 20 s de silencio envía un Enter y espera 5 s | 2 latidos seguidos sin respuesta (unos 45 s con los valores por defecto) |
| Ping opcional (`vigilancia._vigilar_ping`) | Un ping cada 60 s a cada equipo **real** en estado `activo` con IP válida | 3 pings seguidos sin respuesta |

El latido no se envía si hay un comando en curso, si el equipo pide usuario o contraseña, o si la marca no
coincide con el equipo elegido. El ping descarta IP de documentación, loopback, multicast y no válidas.

**Al caer** (`marcar_caido`): evento `%NOC-1-EQUIPO_SIN_RESPUESTA` (severidad 1), incidente automático
(uno solo mientras haya otro abierto por lo mismo), estado `activo` → `inactivo`, registro `DEVICE_DOWN` en
`audit_log` y aviso.

**Al volver** (`marcar_recuperado`): evento `%NOC-5-EQUIPO_RECUPERADO` con el tiempo caído, nota en el
incidente (lo cierra una persona), estado de vuelta a `activo`, registro `DEVICE_UP` y aviso.

- Los avisos de caída y recuperación saltan la severidad mínima y el límite por hora de cada canal.
- Un equipo en `mantenimiento` guarda el evento de la consola pero no avisa; el ping no lo revisa.
- Si se desconecta el cable USB de consola se guarda `%NOC-2-CONSOLA_PERDIDA` (severidad 2), sin
  marcar el equipo como caído.
- `GET /api/dashboard/vigilancia` devuelve los equipos caídos y la configuración del ping.
- **Limitación:** la lista de caídos está en memoria. Si el NOC se reinicia durante una caída no habrá
  evento de recuperación y el equipo quedará en `inactivo` hasta que alguien lo cambie en Inventario.

**Notificaciones por canal:** cada canal tiene su cola (hasta 500 avisos) y su hilo, así que un correo
lento no retrasa a Telegram. Cada envío guarda su demora ("Entregado en X s") en `notifications`.

## 8. Calidad del código

| Regla | Herramienta | Comando |
|---|---|---|
| Errores y estilo de Python (PEP 8, importaciones, sintaxis moderna) | ruff | `ruff check backend` |
| Formato de Python (indentación de 4 espacios, líneas de 110) | ruff | `ruff format backend` |
| Formato de JavaScript, CSS y HTML (2 espacios) | Prettier | `npx prettier --check frontend` |
| Misma indentación en cualquier editor | EditorConfig | archivo `.editorconfig` |

Convenciones:
- Cada archivo empieza con una descripción de lo que hace; cada función y clase tiene la suya (docstring en
  Python, comentario `/** ... */` en JavaScript).
- Los comentarios explican el **por qué** (por ejemplo, por qué no se guarda en memoria), no repiten el código.
- Nombres en español y descriptivos; constantes en MAYÚSCULAS; funciones internas empiezan con `_`.
- Todo texto que viene de un equipo o de un usuario se muestra con `esc()` / `textContent`, nunca como HTML.

Instalar las herramientas: `pip install -r requirements-dev.txt` (ruff) y Node.js para Prettier (opcional).

## 9. Operación diaria

- Iniciar: `iniciar_noc.bat`. Hermes: `hermes gateway run` (o su tarea programada).
- Respaldo: `python -m backend.scripts.respaldo exportar`.
- Verificación: `python -m backend.scripts.pruebas_v1` (31 pruebas) y
  `python -m backend.scripts.pruebas_v11` (15 pruebas de equipo apagado y notificaciones, ~1 minuto, sin
  cable ni Telegram). Las dos usan una base temporal y escriben su informe en `docs/evidencias/`.
- Apagado planeado de un equipo: ponerlo antes en `mantenimiento`.
- Despliegue y rollback: ver [11_despliegue_rollback.md](11_despliegue_rollback.md).
