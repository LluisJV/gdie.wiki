# Wiki España desde Casa

## Índice

- [Introducción](#introducción)
- [P1](#p1)
  - [Vtts](#vtts)
  - [Herramientas IA](#herramientas-ia)
  - [Apis](#apis)
  - [Calidad y formato de video](#calidad-y-formato-de-video)
  - [Reproductor de video](#reproductor-de-video)
  - [Text To Speech](#text-to-speech)
- [P2](#p2)
  - [Cuestionario Interactivo](#cuestionario-interactivo)
  - [Mando a Distancia](#mando-a-distancia)
  - [Mejoras después de la presentación P2](#mejoras-después-de-la-presentación-p2)
    - [Sistema de Salas para Control Remoto](#sistema-de-salas-para-control-remoto)
- [P3](#p3)
  - [Streaming Adaptativo](#streaming-adaptativo)
  - [Blockchain (Theta)](#blockchain-theta)
  - [Mejoras después de la presentación P3](#mejoras-después-de-la-presentación-p3)
    - [Al cambiar a HLS o Blockchain, el video seguía en DASH](#al-cambiar-a-hls-o-blockchain-el-video-seguía-en-dash)
    - [Problemas para reproducir en Firefox](#problemas-para-reproducir-en-firefox)
    - [Recodificación video de Madrid](#recodificación-video-de-madrid)
    - [Gestión segura del API Token de Google Gemini](#gestión-segura-del-api-token-de-google-gemini)


## Introducción
El código de este repositorio de GitHub corresponde a una Web-App llamada 'España desde Casa', donde el usuario puede acceder a reproductores multimedias interactivos de las principales ciudades españolas (Madrid, Barcelona, Valencia y Palma) con funcionalidades de inteligencia artificial integradas.

Cada video sirve como un tour guiado de la ciudad en cuestión, mostrando los lugares más emblemáticos y relevantes. Disponen de subtítulos (narrados gracias a Text-To-Speech) y explicaciones detalladas en Español, Catalán y Inglés para hacer el contenido más accesible. Además, debajo de las explicaciones, se disponen de capítulos para que el usuario pueda redirigirse al momento exacto del vídeo que le interese. Finalmente, a la derecha del video se encuentra un mapa donde, en tiempo real, se ubica donde está aquello que se muestra en el video.

## P1

### Vtts
Dentro del proyecto disponemos de 28 archivos vtt. Cada ciudad tiene 7 archivos: 3 para subtítulos en los diferentes idiomas, 3 para las explicaciones detalladas en los diferentes idiomas y 1 para las ubicaciones en el mapa. Los timestamps de los archivos permiten dar la información en tiempo real de forma precisa.

### Herramientas IA
Para crear los subtítulos de los vídeos hemos utilizado Google Gemini, que, a partir de capturas de los vídeos, identificaba los lugares mostrados. Con esta información, generamos los archivos VTT utilizando ChatGPT, que también nos proporcionaba las ubicaciones correspondientes.

Inicialmente intentamos realizar este proceso directamente con Google AI Studio, configurando un prompt de sistema y definiendo un output en formato JSON para extraer de forma estructurada el nombre del monumento junto con las marcas de tiempo de inicio y fin de cada corte del vídeo. Sin embargo, además de que algunas ubicaciones eran incorrectas (lo que requería una validación manual), las marcas de tiempo no resultaban suficientemente precisas, por lo que finalmente descartamos esta opción.

Finalmente optamos por un enfoque manual: en cada corte del vídeo, capturábamos una imagen que enviábamos a Gemini para identificar el monumento, y luego utilizábamos Google Maps para buscar y verificar las coordenadas de cada ubicación.

### Apis
Utilizamos una API de OpenStreetMap para mostrar las ubicaciones en tiempo real. También se utiliza la Web Api SpeechSynthesis para la funcionalidad de TTS en los vídeos.

### Calidad y formato de video
Los videos disponen de tres calidades: 4k, 1080p y 480p. Además, están tanto en formato mp4 como en webm para asegurar de que todos los navegadores puedan reproducir los videos.

### Reproductor de video
Inicialmente, utilizamos el reproductor Playr. Sin embargo, para poder cambiar la calidad sin necesidad de refrescar el video, tuvimos que migrar a Video.js.

### Text To Speech
La funcionalidad de Text-to-Speech (TTS) permite leer en voz alta los subtítulos de los vídeos, mejorando la accesibilidad. Esta integrado dentro del propio reproductor de vídeo (Video.js) como un botón para que el usuario pueda activarlo y desactivarlo.

## P2

### Cuestionario Interactivo
Este cuestionario interactivo recomienda una de las cuatro ciudades españolas disponibles en la web-app, basado en los gustos de los usuarios.

El cuestionario está formado por 5 preguntas, mostrando una barra de progreso para representar cuántas preguntas se han respondido. Una vez finalizada la encuesta, se muestra una pantalla de carga mientras Google Gemini genera la recomendación con una justificación de por qué se ha elegido esa ciudad. Finalmente, la recomendación incluye un enlace directo al vídeo de la ciudad.

Para hacerlo, hemos usado Google AI Studio, una plataforma donde se pueden probar prompts. Hemos definido un output en formato JSON para que las respuestas del modelo siempre sigan una estructura fija. Esta estructura está formada por la ciudad recomendada y una descripción y justificación de la respuesta (para hacer razonar un poco más al modelo y mejorar las respuestas).

### Mando a Distancia
También se ha implementado un sistema de control remoto en tiempo real entre dispositivos gracias a la tecnología WebSockets (Node.js). El control remoto (el cual se ha registrado previamente en el servidor) es capaz de enviar comandos (play, pausa, volumen, avanzar 10 segundos, retroceder 10 segundos) mediante emisiones de eventos. El servidor recibe el evento y se lo reenvía al reproductor principal para que realice la acción.

Este sistema funciona mediante WebSockets, manteniendo una conexión persistente donde uno o más dispositivos pueden conectarse y enviar comandos al servidor en función de las acciones que quieran realizar. De esta forma se mantiene una conexión segura, fiable y con muy baja latencia.



### Mejoras después de la presentación P2 

#### Sistema de Salas para Control Remoto

Se ha implementado un sistema de salas que permite emparejar controles remotos con pantallas específicas. Cada vez que se abre una página de reproducción de video, el servidor le asigna automáticamente un código único de 4 dígitos que se muestra visiblemente en la pantalla.
Para controlar una pantalla específica, el usuario debe ingresar este código en la aplicación de control remoto. Este sistema garantiza que cada control remoto se conecte únicamente a la pantalla deseada, permitiendo que múltiples usuarios utilicen la aplicación simultáneamente sin interferencias entre ellos.



## P3

### Streaming Adaptativo
Hemos aplicado Streaming Adaptativo en DASH y en HLS en la reproducción de vídeo para que la calidad de la misma se adapte dinámicamente a las condiciones de red del usuario.

La selección de formato (DASH o HLS) se realiza dinámicamente desde un menú desplegable `(#streamFormat)`. Al cambiar la opción, se invoca la función `changeVideoFormat(format)` que:

1.  Pausa la reproducción actual y guarda el momento actual del video.
2.  Carga una nueva fuente de video según el formato seleccionado (DASH, HLS, BLOCKCHAIN (en el caso de Madrid)).
3.  Restaura la reproducción, subtítulos activos y mantiene la experiencia del usuario.

### Blockchain (Theta)

El reproductor permite también la reproducción de video desde la red descentralizada de Theta. Se trata de una teconlogía Blockchain que actua como una infraestructura descentralizada para video y entrega de datos.

En este caso, usamos una URL proporcionada por Theta Video que entrega un manifest HLS `(.m3u8)` desde su red distribuida.

La opción de reproducir en Blockchain solo la tenemos en el video de Madrid, dado que es el único video donde hemos aplicado esta tecnología.



### Mejoras después de la presentación P3

Después de la presentación de la P3, se implementaron correcciones clave que permitieron que el Streaming Adaptativo (DASH/HLS) y el Streaming vía Blockchain (Theta) funcionaran correctamente en todos los navegadores. Aquí se documentan los tres problemas principales detectados y cómo fueron solucionados.

Además, también solucionamos el problema de seguridad que teniamos con la gestión del API Token de Google Gemini

#### Al cambiar a HLS o Blockchain, el video seguía en DASH

Aunque el usuario cambiaba el formato en el selector, el reproductor seguía reproduciendo la fuente DASH porque la nueva fuente no se aplicaba correctamente.

Para solucionarlo, se revisó la función `changeVideoFormat(format)` para asegurarse de que la fuente se cambia con `player.src(source)` y ahora se espera correctamente al evento `loadedmetadata` antes de reanudar la reproducción y aplicar los subtítulos.

#### Problemas para reproducir en Firefox

En un inicio, el reproductor no funcionaba correctamente en Firefox debido a un error clave en el código JavaScript (player.js):

    plugin "qualitySelector" does not exist

La configuración del reproductor incluía el `qualitySelector: false`, que causaba un fallo al no estar el plugin cargado. En la mayoría de navegadores este fallo no daba problema en la reproducción del video, pero Firefox era más estricto y mostraba el error inmediatamente, impidiendo cargar correctamente el reproductor.

El error fue corregido eliminando la configuración inválida del plugin. Tras ello, el reproductor ya funciona correctamente también en Firefox.

#### Recodificación video de Madrid

Tras estos cambios, nos dimos cuenta de que aun así el video de Madrid no se podia reproducir en Firefox. Investigando vimos que era por como estaba codificado el video (no nos permitia reproducirlo con ciertos reproductores en local de nuestros pc).

Por lo tanto, el video `videoMadrid_4k.mp4` lo recodificamos para que, tras generar los manifests tanto de DASH como de HLS y del Blockchain, se fuese capaz de rerpoducir el video en todos los navegadores.

Utilizamos este comando:
`ffmpeg -i videoMadrid_4k.mp4 -c:v libx264 -profile:v high -level:v 5.1 -pix_fmt yuv420p -preset slow -crf 20 -c:a aac -b:a 128k -movflags +faststart videoMadrid_h264.mp4`

Este comando de ffmpeg convierte el video a formato H.264 con perfil high y nivel 5.1, asegura un formato de píxeles compatible (yuv420p) y activa +faststart para que el video pueda reproducirse de forma progresiva desde el navegador sin necesidad de descargarlo por completo. 

#### Gestión segura del API Token de Google Gemini

Anteriormente en la P2, la API key de Google Gemini estaba visible en el código JavaScript del cliente, lo cual no era seguro dado que cualquiera con acceso a la web podía inspeccionar el código y copiar la clave.

Ahora la API key ya no está expuesta públicamente:

1.  Se ha movido al código del servidor, donde queda protegida.
2.  Las peticiones que antes iban directamente desde el navegador a Gemini, ahora pasan por el servidor antes de llegar a Gemini.