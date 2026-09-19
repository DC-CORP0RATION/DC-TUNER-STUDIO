# DC TUNER STUDIO

Interfaz web de escritorio para calibración, telemetría y análisis de logs de **MegaSquirt** y **Speeduino**. La experiencia está diseñada para PC Windows 64-bit y Linux 64-bit, con una vista pública permanente y un servicio local opcional para acceder a la ECU por USB/serie.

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

La web permanente funciona como interfaz, demostración y analizador de archivos. Los navegadores no pueden acceder directamente al puerto USB de una ECU de forma segura y universal. Para conexión real utiliza el servicio local incluido en el repositorio original `dcg0/DCtuneRstudio` desde la PC Windows o Linux, y abre esta interfaz desde el navegador local.

El sitio público **no sube logs ni ejecuta comandos en la ECU**. El modo visible por defecto es simulación. Para hardware real, el puente local admite puertos COM de Windows y `/dev/ttyUSB*`/`/dev/ttyACM*` de Linux; Speeduino usa su perfil binario y MegaSquirt conserva el transporte genérico hasta seleccionar la variante exacta de firmware.

## Matriz de protocolos

| Familia | Perfil de transporte | Lectura en el puente local |
| --- | --- | --- |
| Speeduino | USB/serie, 115200 8N1, petición `A`, 120 bytes little-endian | RPM, MAP, temperatura, AFR, avance, TPS y voltaje |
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

El proyecto utiliza el scaffold `web-static` de Manus WebDev. Los recursos grandes se sirven desde Manus Storage. La imagen de portada se encuentra en:

```text
/manus-storage/1000033042_6e681eb2.png
```

## Estado del proyecto

Esta versión está remasterizada para PC Windows/Linux. La web es permanente y el hardware real permanece separado en el servicio local para evitar exponer puertos serie, credenciales o comandos de ECU en internet.
