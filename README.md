# DC TUNER STUDIO

![DC TUNER STUDIO](client/public/splash.jpg)

> Estudio web local para calibración, telemetría y análisis de registros de MegaSquirt y Speeduino en Debian 12.

Interfaz web de escritorio para calibración, telemetría y análisis de logs de **MegaSquirt** y **Speeduino**. La entrega funciona con **ECU real únicamente**: el modo offline en Debian 12 conecta USB/serie y el sitio online sirve como interfaz de configuración/documentación, pero nunca inventa ni simula datos de motor.

## Qué incluye

- Panel en vivo con **tacómetro circular**, **velocímetro circular**, AFR y temperatura CLT.
- Simulador de telemetría para revisar la interfaz sin conectar una ECU.
- Editor visual de tablas de ajuste con copia local, edición por celda y exportación.
- Visor web de logs inspirado en los flujos de MegaLogViewer: CSV/LOG/TXT, filtros, gráfica y reproducción.
- VE Analyze con sugerencia por celdas usando muestras del log y AFR objetivo 14.7.
- Selector y documentación de perfiles MegaSquirt y Speeduino.
- Guía de uso interactiva para instalar, conectar, probar, cargar mapas y analizar registros.
- Mini agente local **Agente DC**, sin llamadas externas, que responde preguntas sobre la configuración de la aplicación, USB/serie, mapas, logs, AFR, RPM, velocidad y seguridad.
- Diagnóstico preparado para habilitarse con conexión local.
- Interfaz oscura, responsive y optimizada para escritorio.

## Importante sobre hardware

La web funciona como interfaz y analizador de archivos reales. Los navegadores no acceden directamente al puerto USB: el servicio Flask local incluido en `dcg0/DCtuneRstudio` abre la ECU y sirve el panel en Debian 12. La operación offline no necesita internet; el modo online permite consultar la configuración, pero no tiene acceso al USB local ni muestra telemetría inventada.

### Indicador de conexión

La cabecera y el panel lateral muestran en tiempo real uno de cuatro estados: **ECU conectada**, **simulación**, **ECU desconectada** o **error de conexión**. El navegador consulta `/api/status` cada 500 ms; cuando una ECU conectada deja de responder aparece una alerta visible y una notificación, y cuando vuelve a responder se notifica la recuperación de la telemetría.

### Lucy, asistente local

El chat integrado se llama **Lucy** y usa `client/public/lucy.jpg` como avatar local, sin depender de internet. Su base de conocimiento cubre instalación Debian 12, puertos USB/TTY, permisos `dialout`, baudrate 8N1, protocolos Speeduino y MegaSquirt, archivos INI/MSQ/BIN, RPM, VSS, AFR, MAP, CLT, voltaje, tablas VE/Spark, CSV/LOG, VE Analyze, respaldos, DTC, actuadores, errores del servicio y seguridad de pruebas. Las respuestas son informativas y no habilitan por sí solas escritura peligrosa en la ECU.

El modo visible por defecto es simulación. Para hardware real, el puente local admite `/dev/ttyUSB*` y `/dev/ttyACM*`; Speeduino usa su perfil binario y MegaSquirt conserva el transporte genérico hasta seleccionar la variante exacta de firmware.

## Matriz de protocolos

| Familia | Perfil de transporte | Lectura en el puente local |
| --- | --- | --- |
| Speeduino | USB/serie Debian, 115200 8N1, petición `A`, 120 bytes little-endian | RPM, MAP, temperatura, AFR, avance, TPS y voltaje |
| MegaSquirt-II / MS2-Extra | USB/serie, 115200; realtime con `a`, CAN ID y table index | Parser genérico y transporte; requiere `.ini` para offsets binarios |
| MegaSquirt-III / MicroSquirt | Firmware Default, protocolo definido por `.ini`, posible CAN | Requiere seleccionar la definición exacta antes de leer/escribir tablas |

No se mezclan offsets de Speeduino con MegaSquirt y no se habilitan escrituras automáticas sin una definición de firmware confirmada.

## Desarrollo

Requisitos: Node.js 22 o superior y pnpm.

```bash
pnpm install
pnpm dev
```

La aplicación se sirve en `http://localhost:3000`.

## Compilación de producción

```bash
pnpm check
pnpm build
```

El build genera los archivos estáticos de Vite y el servidor de producción del template WebDev.

## Uso rápido

1. Abre **Panel en vivo** y confirma que el simulador mueve tacómetro, velocímetro y AFR.
2. En **Guía de uso**, sigue los seis pasos de preparación.
3. En **Ajuste de mapas**, carga o edita una copia de tu tabla; guarda una revisión antes de cambiar valores.
4. En **Logs y VE Analyze**, abre un CSV, aplica filtros y revisa las señales.
5. Ejecuta VE Analyze y revisa la sugerencia antes de aplicarla a la tabla local.
6. Pregunta al **Agente DC** si necesitas ayuda con Speeduino, MegaSquirt, conexión, AFR, RPM, velocidad o seguridad.

## Publicación

El proyecto utiliza el scaffold `web-static` de Manus WebDev. Para la entrega offline, la imagen de portada se incluye localmente en `client/public/splash.jpg` y no depende de Manus Storage ni de internet. La copia JPEG optimizada mantiene la imagen proporcionada y queda por debajo del límite de publicación de medios.

## Estado del proyecto

Esta versión está remasterizada para Debian 12 con operación offline y online. El hardware real permanece separado en el servicio local para evitar exponer puertos serie, credenciales o comandos de ECU en internet.

## Estructura del repositorio

```text
client/                 interfaz React publicada y modo online
local-bridge/           servidor Flask, serie, Speeduino y servicio Debian 12
local-bridge/tests/     pruebas del parser y de la API local
client/public/splash.jpg portada incluida para uso offline
```

Para instalar el puente en Debian 12, entra en `local-bridge/` y ejecuta `sudo sh instalador.sh`. Después abre el panel local en `http://192.168.50.10:8080/`. Para trabajar online, usa la publicación WebDev del sitio; el modo online no tiene acceso al USB de la PC.
