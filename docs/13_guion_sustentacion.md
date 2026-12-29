# Guion de sustentación — Corte 3 (v1.1.0)

Duración sugerida: 12 a 15 minutos. Antes de empezar: NOC y Hermes encendidos, sesión de `deduardo`
abierta, otra ventana en incógnito con un operador, y el `.env` **cerrado**. El equipo real debe estar
conectado por consola y en estado `activo` (en `mantenimiento` no avisa).

| Min | Qué decir | Qué mostrar |
|---|---|---|
| 0–1 | Problema y objetivo: un NOC basado en Syslog que no se deja manipular por una IA | README y Resumen |
| 1–2 | Evolución del MVP v0.2.0 a v1.1.0: base en la nube, roles, Telegram, consola real, puertos, cambios con aprobación, agente auditor y detección de equipo apagado | CHANGELOG |
| 2–4 | **Consola real sin IP**: el equipo se conecta por cable y sus logs llegan solos | Consola → Equipo REAL; captura de `%LINK-3-UPDOWN Fa0/23` |
| 4–6 | **Equipo apagado**: el silencio es la señal; el NOC pregunta con un Enter ("latido") y, si no contesta 2 veces, avisa | Apagar el equipo, seguir con el punto siguiente y volver a los ~45 s: `%NOC-1-EQUIPO_SIN_RESPUESTA`, incidente, semáforo en rojo y Telegram; al encenderlo, "recuperado" |
| 6–7 | **Puertos por evento**: en qué puerto pasó y qué hay conectado | Eventos → botón 🔌 → Puertos de LAB-SW01 |
| 7–8 | **Cambios con aprobación humana**: quien propone no aprueba; respaldo, verificación y rollback | Cambios: #4 rechazado, #3 con rollback automático |
| 8–9 | **Agente auditor con Hermes Agent**: qué hizo cada usuario desde que entró hasta que salió | Auditoría IA → Ver sesiones → Generar informe |
| 9–10 | Seguridad del agente: solo lee, las inyecciones se le ocultan, Hermes solo local y con clave; la IA redacta pero un humano revisa | Hallazgo "texto omitido" y política de la consola |
| 10–11 | **Notificaciones sin inundar**: agrupación, silencio de 30 min, máximo por hora; cada canal con su cola, Telegram no espera al correo | Telegram en el celular |
| 11–13 | **Marcha blanca**: 7 hallazgos reales y cómo se corrigieron | `09_bitacora_marcha_blanca.md` |
| 13–14 | **Pruebas**: 31 automáticas de la v1.0.x y 15 de la v1.1.0; carga, tormenta, respaldo, recuperación y equipo apagado | `resultados_pruebas_v1.md` y `resultados_pruebas_v11.md` |
| 14–15 | Limitaciones y siguientes pasos: acceso remoto por VPN (Tailscale), dashboard en la nube con agente local de consola, retención y búsqueda de logs | — |

## Preguntas probables

- **¿Por qué no por IP?** Los equipos del laboratorio no tenían red de gestión; el cable de consola no la necesita y es como trabaja un técnico en sitio.
- **¿Cómo sabe el NOC que un equipo se apagó, si apagado no envía logs?** Le pregunta: tras 20 s de silencio envía un Enter por la consola y, si falla 2 veces seguidas, lo declara caído. Con IP también puede usar ping (`NOC_MONITOREO_PING=true`, apagado por defecto).
- **¿Y si lo apagan a propósito?** Se pone en `mantenimiento`: el evento queda guardado, pero no avisa.
- **¿Y si solo se desconecta el cable USB?** Es otro evento, `%NOC-2-CONSOLA_PERDIDA`; el equipo no se marca como caído.
- **¿Y si la IA se equivoca?** Solo redacta; los hallazgos los marcan reglas fijas y el informe lo revisa un humano. En el informe #1, Hermes interpretó mal "0 logs capturados"; por eso la revisión humana es obligatoria.
- **¿Y si alguien mete una orden en un log?** Se marca como sospechoso, nunca se ejecuta y no llega al agente.
- **¿Qué pasa si un cambio sale mal?** Rollback automático (se vio en el #3) y nunca se guarda en memoria.
