# Manual de usuario — NOC Syslog Inteligente v1.1.0

> Los equipos, direcciones IP y eventos de ejemplo son **SIMULADOS**. Los equipos reales del
> laboratorio se registran aparte y sus IP no se publican.

## 1. Requisitos

- Windows 10/11 (también funciona en Linux o macOS).
- Python 3.12 o superior, con la opción "Add Python to PATH".
- Git.
- Un navegador moderno (Chrome, Edge o Firefox).
- Opcional: cable de consola USB–RJ45 para conectar un equipo real.

## 2. Instalación (solo la primera vez)

```powershell
git clone https://github.com/murillodanny058-cmd/noc-syslog-inteligente.git
cd noc-syslog-inteligente
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
python -m backend.scripts.init_db
python -m backend.scripts.crear_admin
```

`crear_admin` pide el usuario y la contraseña del administrador (mínimo 10 caracteres, con letras y
números). Los valores reales de Telegram, correo o base de datos van **solo** en `.env`, nunca en GitHub.

Si PowerShell bloquea la activación del entorno, ejecute primero:
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

## 3. Iniciar, entrar y detener el sistema

Haga doble clic en `iniciar_noc.bat`: abre el servidor y el navegador. También puede hacerlo a mano:

```powershell
.\venv\Scripts\Activate.ps1
uvicorn backend.app.main:app --reload
```

- Dashboard: http://127.0.0.1:8000/
- Documentación de la API: http://127.0.0.1:8000/docs
- Para detenerlo: `Ctrl + C` en la terminal.

Entre con su usuario y contraseña. La sesión dura 8 horas; use **Salir** al terminar. Tras 5 intentos
fallidos en 10 minutos, el acceso se bloquea temporalmente.

| Rol | Qué puede hacer |
| --- | --- |
| Operador | Ver, filtrar, gestionar incidentes, generar configuraciones, usar la consola y proponer cambios |
| Aprobador | Lo anterior, conectar la consola real y aprobar, ejecutar o deshacer cambios de otras personas |
| Administrador | Todo: también el inventario, los usuarios y el agente auditor |

El administrador crea los demás usuarios en http://127.0.0.1:8000/docs, con `POST /api/users`.

## 4. Uso del dashboard

### 4.1 Resumen

Muestra tarjetas con equipos, eventos, críticos (0 a 3), sospechosos e
incidentes abiertos; un gráfico por severidad (0 a 7); el semáforo de equipos
y las listas de críticos y de posibles inyecciones para IA. Se actualiza cada
15 segundos. El botón **Simular tráfico** genera 30 mensajes de los tres
fabricantes, más un ataque de fuerza bruta y un intento de inyección.

| Semáforo | Significado |
| --- | --- |
| Verde | Sin eventos críticos en las últimas 24 horas |
| Rojo | Con eventos críticos, o **SIN RESPUESTA hace N min** si el equipo no contesta |
| Gris | En mantenimiento, inactivo o en estado desconocido |

### 4.2 Eventos

Filtre por fecha (desde y hasta), marca, equipo, severidad máxima o solo
sospechosos, y presione **Filtrar**. No se permiten fechas futuras. El botón
**Crear incidente** de cada fila convierte el evento en un incidente, y el botón
🔌 muestra el puerto donde ocurrió, su estado y qué hay conectado.

### 4.3 Incidentes

- **+ Nuevo incidente manual:** título, severidad, equipo y responsable.
- Los botones cambian según el estado: **Asignar** (abierto), **Iniciar trabajo**
  (asignado) y **Cerrar** (exige una resolución de al menos 10 caracteres).
- Un incidente cerrado no se puede modificar.
- Los incidentes "Equipo sin respuesta" los abre el NOC solo (vea la sección 5).
  Cuando el equipo vuelve se agrega una nota, pero cerrarlos es tarea de una persona.

### 4.4 Inventario

Solo el administrador agrega, edita o elimina equipos. Los equipos simulados
deben usar IP de documentación: 192.0.2.x, 198.51.100.x o 203.0.113.x. Los
reales se registran con **Tipo de equipo: Real (laboratorio)** y nombre con
prefijo `LAB-`. No puede haber dos equipos con la misma IP. Un equipo con
eventos o incidentes no se puede eliminar: márquelo como **inactivo**.

### 4.5 Configuraciones

Elija un equipo del inventario (o escriba los datos), el servidor NOC, puerto,
protocolo, severidad mínima, facility, interfaz y NTP. Presione **Generar
configuración**. Revise las **advertencias**, use **Copiar** y haga clic en un
comando de **Verificación** para probarlo en la consola.

### 4.6 Consola simulada

Elija el equipo y quién escribe (**Operador** o **Agente de IA**). Escriba
`help` para ver los comandos permitidos. Use las flechas ↑ ↓ para el historial.
Colores: verde (lo escrito), blanco (respuesta), rojo (bloqueado), naranja
(inválido) y amarillo (no permitido). La consola es de solo lectura.

### 4.7 Consola real por cable

1. Registre el equipo en el inventario como **Real (laboratorio)**.
2. Conecte el cable de consola y **cierre PuTTY**: el puerto COM solo lo usa un programa a la vez.
3. En **Consola**, elija el modo **Equipo REAL por cable de consola**, el equipo, el puerto COM y la
   velocidad (normalmente 9600). Presione **Conectar** (rol aprobador o administrador).

Los logs que imprime el equipo llegan solos como eventos, sin necesidad de IP. Si la marca del equipo
conectado no coincide con la del equipo elegido, el NOC lo avisa, no envía comandos y no guarda sus logs.

### 4.8 Cambios

Proponga un cambio del catálogo (envío de logs, descripción de un puerto, apagar o encender un puerto) y
revise la **Vista previa de comandos**. **Otra** persona con rol aprobador debe aprobarlo. El NOC hace un
respaldo, lo aplica, lo verifica y lo deshace si algo falla. Nunca guarda en la memoria del equipo.

### 4.9 Auditoría IA

Solo para el administrador. Elija un usuario y las fechas, presione **Ver sesiones** y luego **Generar
informe con IA**. El agente solo lee; revise siempre el informe, porque la IA puede equivocarse.

## 5. Equipo apagado o sin respuesta

Un equipo apagado no puede avisar que se apagó, así que el NOC le pregunta de dos maneras.

**Latido de consola (automático).** Con la consola real conectada, si el equipo pasa 20 segundos en
silencio, el NOC le envía un Enter. Si no contesta 2 veces seguidas (unos 45 segundos), lo da por caído.

**Ping (opcional).** Sirve para los equipos reales en estado **activo** que tienen IP, sin cable. Viene
apagado; para usarlo, ponga esto en `.env` y reinicie el NOC:

```
NOC_MONITOREO_PING=true
```

Hace un ping por minuto y da por caído el equipo tras 3 fallos seguidos.

| Momento | Qué verá |
| --- | --- |
| El equipo deja de responder | Evento `%NOC-1-EQUIPO_SIN_RESPUESTA`, incidente automático, estado **inactivo**, semáforo en rojo y aviso "NO RESPONDE" |
| El equipo vuelve | Evento `%NOC-5-EQUIPO_RECUPERADO` con el tiempo caído, nota en el incidente, estado **activo** y aviso "recuperado" |
| Se desconecta el cable USB de consola | Evento `%NOC-2-CONSOLA_PERDIDA` |

**Apagado planeado:** antes de apagar el equipo, póngalo en **mantenimiento** en el Inventario. Así no se
envían avisos.

## 6. Notificaciones

Los avisos llegan por los canales configurados en `.env`: Telegram, correo o WhatsApp. Para no saturar, el
mismo problema avisa una vez cada 30 minutos y cada canal tiene un máximo por hora; a los avisos de equipo
caído o recuperado no los frena ese máximo. Cada canal envía por separado: un correo lento no retrasa a
Telegram.

El administrador puede probar un canal en http://127.0.0.1:8000/docs, con `POST /api/notifications/test`.

## 7. Recepción Syslog por red (UDP)

```powershell
# Terminal A: receptor (puerto 5514, lista permitida por defecto)
python -m backend.scripts.syslog_udp_listener

# Terminal B: emisor de prueba (5 formatos, fuerza bruta e inyección)
python -m backend.scripts.enviar_syslog_prueba

# Prueba del control de tormentas (150 mensajes distintos)
python -m backend.scripts.prueba_tormenta
```

Opciones del receptor: `--puerto`, `--host`, `--tipo real` y
`--permitidas 192.0.2.0/24` (redes autorizadas separadas por comas).

## 8. Acceso desde un celular (red doméstica)

`iniciar_noc.bat` ya permite el acceso desde la red. Si lo inicia a mano:

```powershell
uvicorn backend.app.main:app --reload --host 0.0.0.0
```

En el celular, conectado a la misma Wi-Fi, abra `http://<IP-del-PC>:8000`
(consúltela con `ipconfig`) e inicie sesión. **Advertencia:** la conexión es HTTP,
sin cifrar; úsela solo en redes de confianza.

## 9. Reiniciar los datos (solo con SQLite local)

**Borra todos los eventos, incidentes y usuarios.** Haga antes un respaldo con
`python -m backend.scripts.respaldo exportar`. Detenga el servidor, borre el archivo
`data/noc_syslog.db` y ejecute:

```powershell
python -m backend.scripts.init_db
python -m backend.scripts.crear_admin
```

## 10. Solución de problemas

| Mensaje o síntoma | Solución |
| --- | --- |
| `uvicorn no se reconoce` | Active el entorno virtual. |
| `No module named 'backend'` | Ejecute los comandos desde la carpeta del proyecto. |
| `address already in use` | Ya hay un servidor encendido: cierre la otra terminal. |
| La página se ve sin estilos o con la versión anterior | Recargue con `Ctrl + Shift + R`. |
| El celular no abre la página | Use `--host 0.0.0.0`, la IP del Wi-Fi y marque la red como privada. |
| "Su rol no tiene permiso para esta acción" | Pida la acción a un aprobador o al administrador. |
| El puerto COM no responde | Cierre PuTTY, revise la velocidad (9600) y no elija puertos "Bluetooth". |
| "NO RESPONDE", pero el equipo está encendido | Revise el cable de consola; con ping, revise la IP y que el equipo acepte ping. |
| Un equipo caído no avisó | Puede estar en **mantenimiento**, o no tener ni consola conectada ni ping activo. |
| El equipo ya volvió, pero sigue **inactivo** | El NOC se reinició durante la caída: cámbielo a **activo** en el Inventario. |

<!-- FIN MANUAL -->
