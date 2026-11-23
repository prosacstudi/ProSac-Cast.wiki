# ProSac Cast 4.73 x64
## Manual oficial de usuario y guía de funcionamiento

**Desarrollado por PRO SAC STUDI**

Bienvenido al manual oficial de ProSac Cast. En esta documentación encontrarás una explicación detallada de las herramientas, funciones, configuraciones y posibilidades que ofrece el programa para trabajar con audio y realizar transmisiones de radio por Internet.

ProSac Cast es una aplicación para Windows diseñada para capturar audio desde dispositivos del equipo, mezclar diferentes entradas, mejorar y procesar el sonido, realizar grabaciones y distribuir una misma señal de audio hacia varios servidores de transmisión.

Su objetivo es reunir en un solo programa las principales herramientas necesarias para operar una emisora de radio por Internet, desde la selección de la fuente de audio hasta la transmisión, grabación, monitorización y administración de destinos.

Esta guía explica cómo utilizar cada sección, para qué sirve cada herramienta, cómo configurar el programa y cuáles son sus capacidades y limitaciones.

---

# 1. ¿Qué es ProSac Cast?

ProSac Cast es un sistema de captura, procesamiento y transmisión de audio para emisoras de radio por Internet.

El programa permite seleccionar una fuente de sonido del equipo, recibir su señal, procesarla mediante herramientas digitales de audio y enviarla a uno o varios servidores.

También permite incorporar una segunda entrada de audio, como un micrófono, controlar los niveles de ambas entradas, atenuar automáticamente la música cuando interviene la voz, escuchar la señal mediante preescucha y grabar el audio procesado.

Además, dispone de herramientas para administrar destinos de transmisión, configurar metadatos musicales, programar acciones sobre servidores, guardar perfiles de emisora y consultar registros de actividad.

ProSac Cast está pensado para quienes necesitan controlar desde una misma aplicación el audio de una emisora y su distribución a través de Internet.

# 2. ¿Qué puedes hacer con ProSac Cast?

Entre las principales capacidades del programa se encuentran:

- Capturar audio desde dispositivos de entrada de Windows.
- Utilizar una fuente de audio principal y una segunda entrada.
- Incorporar un micrófono a la mezcla.
- Regular independientemente los niveles de las entradas.
- Silenciar cada entrada cuando sea necesario.
- Controlar el panorama de la segunda entrada.
- Atenuar la música automáticamente cuando interviene la voz mediante Ducking.
- Monitorizar la señal mediante preescucha y PFL.
- Mejorar el sonido mediante procesamiento DSP.
- Utilizar ecualización de siete bandas.
- Controlar ganancia, compresión, umbral y limitación.
- Aplicar ajustes predefinidos para voz y música.
- Ajustar la mezcla entre el audio original y el procesado.
- Transmitir a varios destinos de radio simultáneamente.
- Utilizar conexiones nativas Icecast y SHOUTcast v1.
- Configurar destinos avanzados mediante FFmpeg.
- Trabajar con diferentes códecs y formatos, según las capacidades instaladas.
- Grabar la señal maestra en WAV o MP3.
- Consultar los niveles de audio y los indicadores de señal.
- Administrar información musical y metadatos por destino.
- Programar acciones de pausa y reanudación de destinos.
- Guardar configuraciones y exportar perfiles de emisora.
- Importar perfiles compatibles.
- Consultar registros y exportar diagnósticos.

# 3. Conociendo la interfaz principal

La ventana principal concentra las herramientas de operación del programa.

En la parte superior encontrarás los accesos a las diferentes secciones y el control maestro de emisión.

## Control maestro ON / OFF

Este interruptor permite habilitar o detener la transmisión general.

Cuando está en ON, ProSac Cast puede transmitir a los destinos que estén habilitados individualmente.

Cuando está en OFF, se detienen los envíos de audio.

Es importante comprender que activar el control maestro no significa que todos los destinos estén necesariamente transmitiendo. Cada destino también debe estar habilitado y correctamente configurado.

## Botón GUARDAR

Permite guardar la configuración actual del programa.

Los cambios importantes también cuentan con mecanismos de guardado automático, pero es recomendable utilizar GUARDAR después de realizar una configuración importante.

## Accesos a los paneles

La barra superior permite abrir directamente las principales herramientas:

- DSP: mezclador y procesamiento de audio.
- Conexión: configuración de servidores y protocolos.
- Audio: selección de dispositivos y captura.
- Metadatos: información musical y archivos de canción.
- Programación: administración de turnos y horarios.

Cada panel puede abrirse para trabajar con su configuración correspondiente.

# 4. Selección y captura de audio

El apartado AUDIO permite elegir desde dónde recibirá el sonido ProSac Cast.

Esta es una de las configuraciones más importantes, porque la calidad de la transmisión depende en gran medida de la señal que recibe el programa.

## Seleccionar el dispositivo de audio

Abre el panel AUDIO y busca la lista de dispositivos disponibles.

Selecciona el dispositivo que deseas utilizar como fuente principal.

Puede tratarse de una interfaz de audio, una entrada de línea, un dispositivo de captura o una fuente de audio de Windows compatible.

El programa utiliza WASAPI en modo compartido para la captura.

Este modo permite trabajar con dispositivos de audio administrados por Windows sin exigir que la aplicación tome el control exclusivo del dispositivo.

## Actualizar dispositivos

Utiliza el botón de actualización cuando conectes un dispositivo nuevo o cuando no aparezca una entrada que esperabas encontrar.

El programa vuelve a enumerar los dispositivos disponibles.

## Probar señal

Después de seleccionar una fuente, utiliza PROBAR para comprobar que el dispositivo está entregando audio.

Revisa los indicadores de nivel y verifica que exista señal.

Si no aparece actividad, comprueba el volumen de Windows, las conexiones físicas, la selección del dispositivo y los permisos correspondientes.

## Bitrate de captura y transmisión

El panel permite seleccionar entre los siguientes valores:

- 96 kbps.
- 128 kbps.
- 160 kbps.
- 192 kbps.
- 256 kbps.
- 320 kbps.

El bitrate determina la cantidad de datos utilizada por segundo para representar el audio comprimido.

Un bitrate más alto puede conservar más información sonora, pero también requiere mayor ancho de banda.

La calidad final depende igualmente del códec seleccionado, del material original y de las capacidades del servidor receptor.

# 5. Mezclador de audio: Entrada 1 y Entrada 2

ProSac Cast dispone de una entrada principal y una segunda entrada destinada, por ejemplo, a un micrófono u otra fuente compatible.

## Entrada 1

Es la entrada principal de audio.

Desde sus controles puedes regular el nivel de señal y activar MUTE ENTRADA 1 para silenciarla.

Esta entrada puede utilizarse para recibir la música, el audio general del estudio o la fuente principal de la emisora.

## Entrada 2 · Micrófono

Permite incorporar una segunda fuente de audio.

Puedes seleccionar el dispositivo correspondiente, regular su nivel y silenciarlo independientemente de la entrada principal.

También dispone de control PAN para modificar su posición entre los canales izquierdo y derecho.

Esto permite ajustar la distribución estéreo de la segunda entrada.

## Niveles independientes

Los controles NIVEL 1 y NIVEL 2 permiten ajustar la intensidad de cada entrada.

Si la música está demasiado alta, puedes reducir la entrada principal.

Si el micrófono se escucha demasiado bajo, puedes incrementar su nivel sin modificar necesariamente la música.

La finalidad es conseguir una mezcla equilibrada antes de enviarla al procesamiento y a la transmisión.

# 6. Ducking: atenuación automática de música

Ducking permite reducir automáticamente el nivel de la música cuando detecta que la voz supera el umbral configurado.

Es especialmente útil para emisoras que tienen locutores, presentadores o programas hablados.

Por ejemplo, mientras se reproduce música, el locutor puede hablar por el micrófono y el sistema reduce automáticamente el volumen de la música para facilitar la comprensión de la voz.

Cuando termina la intervención, la música recupera gradualmente su nivel.

El panel ofrece los siguientes controles:

**ATENUACIÓN:** determina cuánto se reduce la música durante la intervención de voz.

**ATAQUE:** establece la velocidad con la que comienza la reducción.

**RECUPERACIÓN:** determina cuánto tarda la música en recuperar su nivel.

**UMBRAL VOZ:** establece el nivel a partir del cual se considera que existe una intervención de voz.

Para configurarlo correctamente, realiza pruebas hablando por el micrófono mientras se reproduce música. Ajusta los valores hasta conseguir que la voz se entienda sin que la música desaparezca innecesariamente.

# 7. Preescucha y monitorización PFL

La preescucha permite escuchar localmente el audio que está procesando el programa.

Es una herramienta útil para comprobar cómo está sonando la mezcla antes de depender únicamente de lo que recibe el servidor.

El apartado PREESCUCHA dispone de:

- Selección de la fuente que se desea escuchar.
- Selección del dispositivo de monitorización.
- Control de volumen.
- Activación de la preescucha.

Puedes seleccionar la mezcla completa de transmisión o escuchar individualmente la Entrada 1 o la Entrada 2 mediante PFL.

PFL significa Pre-Fader Listen y permite escuchar una entrada de forma individual para comprobar su señal.

**Importante:** la preescucha es una monitorización local del equipo. No representa una conexión remota al servidor ni garantiza por sí sola que el audio recibido por los oyentes sea idéntico.

# 8. Procesamiento de audio DSP

DSP significa procesamiento digital de señales.

En ProSac Cast, esta sección permite modificar las características del sonido capturado antes de enviarlo a los codificadores y destinos de transmisión.

Es una de las herramientas principales para mejorar el sonido de una emisora.

Desde el panel DSP puedes controlar la ganancia, la compresión, el umbral, la limitación, la ecualización y la mezcla entre señal original y procesada.

## Ganancia

Permite aumentar o reducir el nivel general del procesamiento.

Si la señal llega demasiado baja, puedes incrementar la ganancia.

Si llega demasiado alta, puedes reducirla.

Conviene corregir primero los niveles de entrada antes de aplicar grandes aumentos de ganancia.

## Compresor

El compresor reduce la diferencia entre las partes más suaves y las partes más fuertes del sonido.

Esto ayuda a conseguir una señal más uniforme.

El control COMPRESOR determina la relación de compresión.

Una relación más alta produce una compresión más intensa cuando la señal supera el umbral.

## Umbral

El control UMBRAL determina el nivel a partir del cual comienza a actuar la compresión.

Si el umbral se establece demasiado bajo, una mayor parte del sonido estará sometida a compresión.

Si se establece demasiado alto, solamente las partes más fuertes serán afectadas.

## Limitador

El limitador establece un techo de salida para reducir el riesgo de saturación digital.

Es útil para controlar picos elevados que podrían producir distorsión.

No sustituye una correcta regulación de los niveles de entrada y ganancia.

## Ecualizador de siete bandas

ProSac Cast 4.73 incorpora un ecualizador de siete bandas.

Cada banda permite modificar una zona diferente del espectro de frecuencias.

**Subgraves — 60 Hz:** permite ajustar las frecuencias más profundas, relacionadas con la sensación de profundidad y vibración de los graves.

**Graves — 120 Hz:** permite aumentar o reducir la presencia de las frecuencias graves, dando más cuerpo o reduciendo un sonido excesivamente pesado.

**Medios bajos — 400 Hz:** permite modificar la zona de medios bajos, que influye en la sensación de cuerpo y calidez.

**Medios — 1 kHz:** permite ajustar una zona importante para la presencia general de voces e instrumentos.

**Medios altos — 3 kHz:** permite modificar la claridad y presencia de la voz, así como el ataque de algunos instrumentos.

**Agudos — 7 kHz:** permite controlar el brillo y la definición de los sonidos.

**Super agudos — 12 kHz:** permite ajustar la zona superior del espectro, relacionada con la sensación de aire y detalle.

Cada banda permite ajustes entre -12 dB y +12 dB.

Los valores positivos aumentan la banda seleccionada y los negativos la reducen.

Para mejorar una voz, no es necesario aumentar todas las frecuencias. Lo recomendable es realizar pequeños ajustes, escuchar el resultado y evitar exageraciones que puedan producir un sonido artificial o fatigante.

## Mezcla DSP

El control MEZCLA DSP determina la proporción entre la señal original y la señal procesada.

Al 100 %, se utiliza completamente la señal procesada.

Al reducir el porcentaje, se incorpora una mayor proporción de la señal original.

Esto permite comparar y equilibrar el resultado del procesamiento.

## Preajuste VOZ

El botón VOZ aplica una configuración predefinida de procesamiento orientada a la voz.

Puede servir como punto de partida para locutores y programas hablados.

Después de aplicarlo, puedes modificar manualmente los controles según el micrófono y la voz utilizados.

## Preajuste MÚSICA

El botón MÚSICA aplica una configuración predefinida orientada al procesamiento de música.

Puede utilizarse como punto de partida para una programación musical.

El resultado dependerá de la calidad de la fuente y del material reproducido.

## RESET

Restablece los controles DSP a sus valores de referencia.

Es útil cuando se han realizado muchos ajustes y se desea comenzar nuevamente desde una configuración neutra.

# 9. AUTO GAIN y alerta de silencio

## AUTO GAIN

La función AUTO GAIN realiza un ajuste automático y progresivo de la ganancia de la señal.

Su objetivo es ayudar a mantener un nivel más uniforme cuando existen variaciones de intensidad.

El ajuste es conservador y tiene límites para evitar cambios excesivos.

No es un normalizador profesional de sonoridad LUFS ni sustituye el ajuste manual de ganancia, compresión y limitación.

## ALERTA DE SILENCIO

Permite detectar periodos en los que no se recibe señal de audio.

Cuando se detecta silencio durante el intervalo definido por el sistema, se registra una advertencia.

Esta función ayuda a identificar problemas como una fuente detenida, un dispositivo desconectado o una señal que ha dejado de llegar.

La alerta no debe confundirse con un sistema que sustituye automáticamente la música o recupera una transmisión caída.

# 10. Configuración de servidores y destinos

El apartado DESTINOS permite administrar los servidores a los que se enviará el audio.

Una de las características importantes de ProSac Cast es su capacidad de trabajar con varios destinos dentro de una misma sesión.

Por ejemplo, puedes configurar diferentes servidores para distribuir la señal de tu emisora.

Cada destino mantiene su propia configuración y estado.

## Añadir un destino

Abre el panel CONEXIÓN Y PROTOCOLO.

Selecciona el protocolo que deseas utilizar y completa los datos necesarios.

Dependiendo del protocolo, puedes necesitar:

- Servidor o dirección del host.
- Puerto.
- Montaje.
- Usuario.
- Contraseña.
- Nombre de la emisora.
- Parámetros de salida adicionales para FFmpeg.

Utiliza VALIDAR DATOS para comprobar localmente la configuración antes de añadirla.

La validación local no significa que el servidor remoto haya aceptado una conexión.

Cuando los datos estén preparados, utiliza AÑADIR DESTINO para guardar el servidor en la lista.

## Administrar destinos

Desde la lista de servidores puedes seleccionar un destino, editar su configuración o eliminarlo.

También puedes habilitarlo o deshabilitarlo individualmente.

Cuando el control maestro está ON, solamente los destinos habilitados reciben el envío de audio.

Esto permite administrar varias transmisiones sin necesidad de que todas estén activas al mismo tiempo.

# 11. Protocolos de transmisión nativos

ProSac Cast incorpora tres modalidades nativas de publicación de audio MP3.

## Icecast 2 — SOURCE / MP3

Permite enviar audio MP3 a un servidor Icecast mediante el método SOURCE.

Se necesitan los datos de conexión correspondientes al servidor, puerto, montaje, usuario y contraseña.

El servidor debe admitir este tipo de publicación.

## Icecast 2 — HTTP PUT / MP3

Permite publicar audio MP3 mediante HTTP PUT.

Su utilización depende de que el servidor Icecast esté configurado para aceptar este método.

No todos los servidores ofrecen las mismas configuraciones.

## SHOUTcast v1 — Legacy source / MP3

Permite utilizar el método heredado de publicación de SHOUTcast v1.

La implementación utiliza el puerto base más uno para la conexión de origen.

**Importante:** SHOUTcast v1 no es lo mismo que el protocolo nativo SHOUTcast v2. ProSac Cast no implementa el handshake nativo de SHOUTcast v2 ni sus mecanismos de authhash y stream ID.

# 12. Motor avanzado FFmpeg

ProSac Cast incorpora un adaptador FFmpeg para configurar destinos avanzados de transmisión.

Este motor permite utilizar diferentes protocolos, codificadores y contenedores según las capacidades del ejecutable FFmpeg seleccionado.

Cada destino avanzado puede utilizar su propio proceso de codificación.

Esto permite distribuir una señal hacia diferentes servicios con configuraciones de salida distintas.

## Verificar FFmpeg

Antes de utilizar destinos avanzados, debes disponer de un archivo ffmpeg.exe compatible.

Puedes colocarlo en la carpeta Tools, utilizar una instalación disponible en PATH o seleccionarlo desde el equipo mediante VERIFICAR FFMPEG.

El programa consulta las capacidades anunciadas por el ejecutable.

Si el codificador, muxer o protocolo requerido no está disponible, la combinación no debe considerarse compatible.

## Códecs disponibles según FFmpeg

La lista de opciones contempla:

- MP3 mediante libmp3lame.
- AAC mediante aac.
- AAC+ HE-AAC mediante libfdk_aac.
- AAC+ HE-AAC v2 mediante libfdk_aac.
- Ogg Vorbis mediante libvorbis.
- Opus mediante libopus.
- FLAC mediante flac.

La disponibilidad real depende de la compilación de FFmpeg instalada.

No todas las distribuciones incluyen todos los codificadores.

## Protocolos y formatos avanzados

La interfaz incluye opciones para trabajar con:

- FLV / RTMP.
- MPEG-TS / SRT / RIST.
- RTP.
- RTSP.
- WHIP / WebRTC experimental.
- HLS.
- MPEG-DASH.
- MP3 / Icecast.
- ADTS / AAC.
- OGG.
- FLAC.
- CMAF mediante DASH fragmented MP4.

Estas opciones están sujetas a los componentes disponibles en FFmpeg y a los requisitos del servidor o reproductor receptor.

## Limitaciones del motor avanzado

RTMP requiere un servidor de ingesta compatible y una compilación FFmpeg con soporte correspondiente.

SRT necesita soporte libsrt y parámetros compatibles con el servidor receptor.

RIST requiere una compilación de FFmpeg que incluya librist.

RTSP necesita un servidor que admita publicación mediante ANNOUNCE/RECORD.

RTP necesita un receptor compatible y una configuración adecuada de red, puertos y dirección.

WHIP/WebRTC se ofrece como modalidad experimental mediante FFmpeg. No es un servidor WebRTC genérico ni sustituye los sistemas de señalización propios de cada proveedor.

HLS genera manifiestos y segmentos en una ubicación local. Para que los oyentes puedan acceder a ellos, los archivos deben publicarse posteriormente mediante un servidor HTTP o CDN.

MPEG-DASH también genera archivos y segmentos locales que necesitan un servicio HTTP para su distribución.

CMAF depende de la compatibilidad del muxer y del reproductor o CDN que recibirá los segmentos.

AAC+ requiere una compilación con libfdk_aac, que no está presente en todas las distribuciones de FFmpeg.

ProSac Cast no incluye necesariamente ffmpeg.exe en su distribución. El usuario debe proporcionar una compilación compatible.

# 13. Grabación de audio

ProSac Cast permite grabar la señal maestra procesada.

El control GRABAR WAV / MP3 permite iniciar o detener la grabación local.

La grabación utiliza la señal maestra que ha pasado por la cadena de procesamiento correspondiente.

Esto permite conservar una copia del audio que se está preparando para la transmisión.

El programa muestra el estado de grabación para que puedas identificar si existe una grabación activa.

La ruta y el formato dependen de la configuración disponible al iniciar la grabación.

La grabación local no equivale a una grabación automática de la transmisión recibida desde el servidor remoto.

# 14. Metadatos y canción actual

El panel METADATOS permite administrar la información musical asociada a los destinos compatibles.

Puedes seleccionar un destino y asignarle el archivo de información musical correspondiente.

El programa lee los datos del archivo y utiliza esa información para actualizar la canción que aparece como reproducción actual.

La barra AHORA SUENA permite consultar la información de pista disponible.

Los metadatos son opcionales. Puedes transmitir audio aunque no hayas asignado un archivo de canción.

La lectura de metadatos se realiza por destino y no debe interrumpir el audio cuando un archivo no está disponible.

La opción HTTPS se aplica a las consultas de metadatos cuando corresponda. No significa que todos los protocolos de transmisión nativos utilicen cifrado TLS.

# 15. Programación de turnos

El apartado PROGRAMACIÓN DE TURNOS permite automatizar acciones sobre destinos específicos.

Su finalidad es controlar cuándo un destino debe pausarse o reanudarse, de acuerdo con los horarios configurados.

## Crear un turno

Para crear una programación debes indicar:

- Nombre del turno.
- Hora de inicio.
- Hora de finalización, cuando corresponda.
- Destino que será controlado.
- Acción que se realizará.
- Tipo de repetición.
- Fecha, cuando se trate de una programación de fecha específica.

## Acciones disponibles

La programación dispone de las acciones:

**Pausar:** deshabilita el destino seleccionado según la programación.

**Reanudar:** vuelve a habilitar el destino seleccionado según la programación.

Estas acciones afectan al destino elegido y no sustituyen el control maestro de emisión.

## Tipos de repetición

El programa contempla:

- Todos los días.
- Lunes a viernes.
- Sábados y domingos.
- Cada semana.
- Una sola fecha.
- Solo hoy.
- Solo mañana.
- Días personalizados.

En la modalidad de días personalizados puedes seleccionar los días de la semana en los que se aplicará el turno.

## Administrar programaciones

Utiliza AÑADIR para crear un nuevo turno.

Utiliza ACTUALIZAR para modificar el turno seleccionado.

Utiliza ELIMINAR para retirar una programación.

El calendario semanal permite navegar entre semanas anteriores y posteriores y regresar a la semana actual mediante HOY.

## Reloj y horario

La aplicación muestra la hora local y la información de sincronización de red.

Es importante mantener correctamente configurados el reloj y la zona horaria de Windows.

La programación depende de la hora del equipo y de las condiciones de funcionamiento de la aplicación.

La programación no es un sistema de automatización de contenidos musicales ni un reproductor de listas de reproducción.

# 16. Perfiles de emisora y configuración

ProSac Cast permite conservar la configuración del programa y trabajar con perfiles de emisora.

## Guardar configuración

El botón GUARDAR conserva los ajustes actuales.

La aplicación también programa guardados automáticos después de determinados cambios.

## Exportar perfil

Permite crear un archivo con parámetros de configuración de la emisora.

El perfil incluye información como:

- Nombre de la emisora.
- Bitrate.
- Ajustes DSP.
- Ganancia de las entradas.
- Estado de mute.
- AUTO GAIN.
- ALERTA DE SILENCIO.
- Configuración de Ducking.
- Panorama de la segunda entrada.

Los perfiles no incluyen contraseñas, tokens ni identificadores internos de dispositivos.

## Importar perfil

Permite cargar un perfil compatible.

El programa valida la versión del formato y los valores antes de aceptar la configuración.

Si el archivo no es compatible o contiene valores fuera de los límites admitidos, la importación se rechaza.

## Datos locales

Los ajustes e historial de la aplicación se almacenan en:

%LOCALAPPDATA%\PROSACSTUDI\ProSac Cast

El instalador está preparado para conservar esta carpeta durante las actualizaciones y desinstalaciones.

Aun así, es recomendable exportar los perfiles importantes antes de realizar cambios importantes en el equipo.

# 17. Diagnóstico y registro LOG

El panel LOG permite consultar los eventos y mensajes generados durante el funcionamiento del programa.

Aquí puedes encontrar información relacionada con:

- Inicio y detención de la emisión.
- Estado de los destinos.
- Cambios en los dispositivos.
- Pérdida o recuperación de señal.
- Errores de conexión.
- Problemas con FFmpeg.
- Incidencias de metadatos.
- Advertencias operativas.

Cuando se presenta un problema, revisar el registro puede ayudar a identificar su origen.

## Exportar diagnóstico

La función de exportación de diagnóstico permite generar información para facilitar la revisión de incidencias.

Antes de compartir un diagnóstico, revisa su contenido y evita divulgar contraseñas, claves de emisión, tokens o direcciones privadas.

# 18. Indicadores y medición de audio

ProSac Cast incluye indicadores para observar el comportamiento de la señal.

## Medición estéreo dBFS

Los medidores permiten observar los niveles de los canales izquierdo y derecho.

dBFS significa decibelios respecto al máximo digital.

Cuando la señal se aproxima demasiado a 0 dBFS, existe riesgo de saturación digital.

Conviene mantener niveles adecuados y evitar que los picos permanezcan constantemente en el límite.

## RMS, pico y True Peak estimado

El panel de análisis muestra valores relacionados con la intensidad y los picos de la señal.

RMS representa una medida de nivel promedio.

Pico indica el máximo detectado.

True Peak estimado proporciona una referencia de los posibles picos entre muestras.

Estos indicadores sirven como ayuda para ajustar la señal, pero no sustituyen una medición de sonoridad profesional certificada.

## CPU y RAM

El programa muestra indicadores de utilización de recursos del equipo.

La codificación simultánea hacia varios destinos puede aumentar el consumo de procesador y memoria.

Es recomendable supervisar estos indicadores cuando se utilizan varios destinos FFmpeg.

# 19. ¿Qué no puede hacer ProSac Cast?

Para utilizar correctamente el programa es importante conocer también sus límites.

ProSac Cast no es un servicio de alojamiento de radio. Necesitas contratar o disponer de un servidor de transmisión compatible para distribuir el audio por Internet.

No proporciona automáticamente una cuenta de Icecast o SHOUTcast.

No implementa el protocolo nativo SHOUTcast v2.

No implementa Ultravox, PNM, PNA ni publicación MMS.

No garantiza compatibilidad con Steamcast mediante el adaptador nativo SHOUTcast v1.

No incluye necesariamente FFmpeg en el instalador. Las funciones avanzadas dependen de que el usuario disponga de un ejecutable compatible.

No garantiza que todas las opciones de códecs y protocolos funcionen con cualquier compilación de FFmpeg.

No convierte automáticamente HLS o MPEG-DASH en una transmisión alojada en Internet. Es necesario publicar los archivos generados mediante infraestructura HTTP o CDN.

No sustituye un servidor de streaming ni administra las cuentas de los proveedores de radio.

No garantiza que el servidor remoto acepte una configuración simplemente porque los datos hayan superado la validación local.

No es una aplicación portátil. Se distribuye mediante un instalador para Windows x64.

La preescucha no permite escuchar remotamente la señal desde otro equipo.

La programación controla acciones de pausa y reanudación sobre destinos. No sustituye un sistema completo de automatización de emisoras, programación de canciones o reproducción de listas.

AUTO GAIN no es un normalizador de sonoridad LUFS.

La alerta de silencio registra avisos, pero no sustituye un sistema externo de respaldo automático de audio.

La calidad final depende de la fuente, el dispositivo, los ajustes de procesamiento, el códec, el ancho de banda y el servidor receptor.

# 20. Recomendaciones para obtener una buena calidad de audio

Para conseguir una transmisión estable y un sonido agradable, se recomienda seguir este orden:

1. Selecciona correctamente la fuente principal de audio.
2. Comprueba que el dispositivo entrega señal.
3. Ajusta el nivel de la entrada principal.
4. Configura la segunda entrada si utilizas micrófono.
5. Ajusta el Ducking si necesitas que la música baje durante la voz.
6. Escucha la mezcla mediante preescucha.
7. Configura el ecualizador según las características de tu música o micrófono.
8. Ajusta compresión y limitador con moderación.
9. Revisa los medidores estéreo y evita la saturación.
10. Selecciona un bitrate adecuado para tu conexión y servidor.
11. Configura y valida los destinos.
12. Realiza una prueba de transmisión antes de iniciar una emisión importante.

No existe un único ajuste DSP que sea perfecto para todas las voces, micrófonos y estilos musicales. La configuración debe adaptarse al material de audio y comprobarse mediante escucha.

# 21. Requisitos e instalación

ProSac Cast 4.73 está preparado para:

- Windows 10 de 64 bits.
- Windows 11 de 64 bits.
- Arquitectura x64.

El programa se distribuye mediante un instalador de Windows.

No es una versión portable que pueda ejecutarse simplemente extrayendo una carpeta.

Para instalarlo, ejecuta el instalador oficial y sigue las instrucciones del asistente.

Durante una actualización, la configuración local del usuario se conserva en la carpeta de datos de la aplicación.

Se recomienda guardar los perfiles de emisora antes de realizar actualizaciones importantes.

# 22. Preguntas frecuentes

**¿Puedo transmitir a varios servidores al mismo tiempo?**

Sí. Puedes configurar diferentes destinos y habilitar los que deseas utilizar. La capacidad real dependerá del equipo, la conexión a Internet y los requisitos de cada servidor.

**¿Puedo utilizar un micrófono y música simultáneamente?**

Sí. Puedes utilizar la entrada principal y una segunda entrada para micrófono, regular sus niveles y utilizar Ducking para atenuar la música cuando interviene la voz.

**¿Puedo mejorar el sonido de mi emisora?**

Sí. El procesamiento DSP incluye ganancia, compresor, limitador, ecualizador de siete bandas y mezcla entre señal original y procesada.

**¿Puedo grabar lo que estoy transmitiendo?**

Puedes grabar localmente la señal maestra procesada en WAV o MP3 mediante el control de grabación.

**¿Necesito FFmpeg para utilizar el programa?**

No para los protocolos nativos Icecast SOURCE, Icecast HTTP PUT y SHOUTcast v1. Sí necesitas un FFmpeg compatible para utilizar los destinos avanzados que dependen de ese motor.

**¿Puedo transmitir sin configurar metadatos?**

Sí. Los metadatos son opcionales y puedes transmitir audio sin asignar un archivo de canción.

**¿Puedo programar horarios?**

Sí. Puedes programar acciones de pausa y reanudación sobre destinos específicos, con diferentes modalidades de repetición.

**¿El programa funciona sin conexión a Internet?**

Puedes abrir el programa y utilizar funciones locales de captura, procesamiento y grabación. Sin conexión no podrás enviar audio a servidores remotos ni realizar consultas que dependan de la red.

**¿Se conservan mis configuraciones al actualizar?**

La instalación está preparada para conservar los datos locales del usuario durante la actualización. Es recomendable mantener también una copia de los perfiles importantes.

---

# 23. Información del software

**Nombre:** ProSac Cast  
**Versión:** 4.73 x64  
**Desarrollador:** PRO SAC STUDI  
**Plataforma:** Windows 10 / Windows 11 x64  
**Distribución:** Instalador de Windows

## Descarga oficial

La versión publicada del programa se encuentra disponible en el repositorio oficial:

https://github.com/prosacstudi/ProSac-Cast/releases/latest

## Documentación

Esta Wiki tiene como finalidad explicar el funcionamiento de ProSac Cast, orientar al usuario en la configuración de sus herramientas y describir las capacidades y limitaciones del software.

La documentación corresponde al proyecto ProSac Cast 4.73 x64.

**PRO SAC STUDI — ProSac Cast**  
Captura, procesamiento, grabación y transmisión de audio para radio por Internet.