# Índice de evidencias

Las capturas están en `docs/evidencias/`. Numeración: C + número + fase + tema.

| Captura         | Fase | Qué demuestra                                                      |
| --------------- | ---- | ------------------------------------------------------------------ |
| C01             | 1    | Base de datos creada: 5 tablas y 4 equipos simulados               |
| C02             | 1    | Servidor iniciado                                                  |
| C03             | 1    | `/api/health` responde 200                                         |
| C04             | 1    | `git status` sin entorno virtual ni base de datos                  |
| C05             | 1    | Repositorio en GitHub                                              |
| C06             | 1    | Etiqueta v0.1.0                                                    |
| C07–C09         | 2    | Listar, filtrar y crear equipos                                    |
| C10–C12         | 2    | Rechazo de nombre duplicado, IP inválida e IP real                 |
| C13–C15         | 2    | Editar, eliminar y verificar la eliminación                        |
| C16             | 2    | Auditoría del inventario                                           |
| C17             | 2    | Filtros combinados                                                 |
| C19–C20         | 3    | Parser: RFC 3164 (el `<34>`) y Cisco                               |
| C21–C22         | 3    | Recepción y deduplicación                                          |
| C23             | 3    | Detección de inyección de instrucciones para IA                    |
| C24             | 3    | Simulación multimarca                                              |
| C25–C28         | 3    | Filtros y clasificación de severidades 0 a 7                       |
| C29             | 3    | Protección: equipo con historia no se borra                        |
| C30             | 3    | Alerta SUSPICIOUS_LOG en auditoría                                 |
| C31–C33         | 3    | Recepción real por UDP                                             |
| C34             | 3    | Lista permitida bloqueando un origen                               |
| C35–C43         | 4    | Ciclo de vida de incidentes y sus reglas (API)                     |
| C44–C45         | 4    | Resumen del dashboard y auditoría de incidentes                    |
| C46–C47         | 4    | Dashboard: resumen y simulación                                    |
| C48–C50         | 4    | Filtros e incidentes desde la interfaz                             |
| C51             | 4    | Inventario rechaza IP real                                         |
| C52             | 4    | XSS neutralizado                                                   |
| C53             | 4    | Diseño responsivo en celular                                       |
| C54–C56         | 5    | Configuraciones Cisco, Fortinet y Huawei                           |
| C57             | 5    | Inyección de configuración bloqueada                               |
| C58–C59         | 5    | Consola: `show logging` y filtro                                   |
| C60–C62         | 5    | Consola: bloqueado, encadenado y no permitido                      |
| C63             | 5    | Agente de IA bloqueado                                             |
| C64             | 5    | Consola Huawei                                                     |
| C65             | 5    | Auditoría de la consola con `agente_ia`                            |
| C66–C68         | 5    | Generador web, inyección desde formulario y verificación           |
| C69             | 5    | Sesión completa en consola Cisco                                   |
| C70             | 5    | Modo agente de IA en la consola                                    |
| C71             | 5    | Consola en celular                                                 |
| C72 en adelante | 6    | Flujo de aprobación, suspensión del agente y tormenta (opcionales) |

## Corte 3 — v1.0.0 (marcha blanca)

| Evidencia | Fase | Qué demuestra |
| --- | --- | --- |
| Consola COM15 conectada | 9 | Switch Cisco real conectado por cable, sin IP |
| `%LINK-3-UPDOWN Fa0/23` | 9 | Logs del equipo real capturados como eventos |
| `enable` y `show running-config` bloqueados | 9 | Política de la consola real |
| Puerto Fa0/23 y 27 interfaces | 10 | Puertos por evento y lectura por consola |
| Cambios #3, #4 y #5 | 11 | Rechazo humano y rollback automático |
| `/health` de Hermes e Informe #1 | 12 | Agente auditor con Hermes Agent |
| `resultados_pruebas_v1.md` | v1.0.0 | 31 pruebas automáticas |
| Bitácora | v1.0.0 | [09_bitacora_marcha_blanca.md](09_bitacora_marcha_blanca.md) |

## Después de la marcha blanca — v1.1.0

| Evidencia | Versión | Qué demuestra |
| --- | --- | --- |
| [`resultados_pruebas_v11.md`](evidencias/resultados_pruebas_v11.md) | v1.1.0 | 15 pruebas automáticas: equipo apagado, recuperación, mantenimiento, cable USB, ping y notificaciones por canal |

<!-- FIN ÍNDICE -->
