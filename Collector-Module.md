```
                             .      
                           .~5B.     
                         ~P#@@@?     
                        !@@@@@@@J.   
  ^~~^:.                P@@@@@@&&BY. 
  ^5@@&#G?:            !&@@@@@&!.:.  
    ?@@@@@&!       .^!5@@@@@@@@G     
     B@@@@@&:   ^JG&@@@@@@@@@@@?       '########::'#######::'##::::'##:'##:::'##:
    .#@@@@@@~ ^P@@@@@@@@@@@@@&7         ##.....::'##.... ##:. ##::'##::. ##:'##::
    ?@@@@@@&.^&@@@@@@@@@@@@@@7          ##::::::: ##:::: ##::. ##'##::::. ####:::
    5@@@@@@G G@@@@@@@@@@@@@@@!          ######::: ##:::: ##:::. ###::::::. ##::::
    J@@@@@@#:#@@@@@@@@@@@G?@@G.         ##...:::: ##:::: ##::: ## ##:::::: ##::::
    .P@@@@@@P#@@@@@@@@&BY. ~B@G^        ##::::::: ##:::: ##:: ##:. ##::::: ##::::
      ~YB#&@@@@@@@@@@#P7    .J&&P5!     ##:::::::. #######:: ##:::. ##:::: ##::::
         .::^^^^^^^^^^^:      .^^^:    ..:::::::::.......:::..:::::..:::::..:::::   
._..  ..__..__ .___     __ .__..   .   .___ __.___..__..__     .  ..__..__ .  ..   .___
 | |\/|[__][ __[__     /  `|  ||   |   [__ /  ` |  |  |[__)    |\/||  ||  \|  ||   [__ 
_|_|  ||  |[_./[___    \__.|__||___|___[___\__. |  |__||  \    |  ||__||__/|__||___[___
_______________________________________________________________________________________


```
El propósito principal del \"Módulo Collector\" es obtener capturas
\"Screenshots\".

El software ofrece una interfaz que nos guía en el proceso y nos permite
monitorizar las variables o propiedades del proyecto.

Podemos obtener capturas de sitios web y de archivos de video.

```
_______________________________________________________________________________________

[?] Start 🏁: 
 ❯ Change Language.
   New Project.
   Continue with an Existing Project.

```

**Modo WEB **&** ARCHIVO DE VIDEO**

```
_______________________________________________________________________________________

[?] Type a name for the project: CRASH GAME
[?] Select a source: 
   Use a video file to extract images
 ❯ Use a web page to extract images

```

**Modo WEB:**

Podemos utilizar cualquier sitio web que no requiera autenticación. Si
el sitio web es YouTube, el software se encarga de maximizar la pantalla
y reproducir el video.

Es posible seleccionar una resolución máxima de 5K (5120 píxeles de
ancho por 2880 píxeles de alto). Esto permite cargar más contenido de un
sitio web o renderizar texto con una mayor cantidad de píxeles,
mejorando así la posibilidad de obtener buenos resultados en el proceso
de OCR.

Una vez que ingresamos el nombre del proyecto, el sitio web y la
resolución , el programa nos pregunta cuánto tiempo deseamos que dure el
video para tomar las capturas que se utilizarán en el proceso de
configuración.

```
_______________________________________________________________________________________

1: Selection of Virtual Screen Resolution:
   A lower resolution increases FPS in all image detection and capture processes but 
   reduces the accuracy of optical character recognition. A 4K resolution (3840x2160) 
   is recommended for most requirements.

2: Preparing the Screen Recording:
   We will record the screen of the selected website. Adjust the recording duration as needed
   to capture the initial images of interest on the website. Make sure the recording time is 
   sufficient to capture all relevant information.

[?] Select the virtual screen resolution to be used throughout the project.: 
 ❯ FOUR K: 3840 x 2160
   FULL HD: 1920 x 1080
   TWO K: 2560 x 1440
   FIVE K: 5120 x 2880
   ⏎ Return to the Main Menu
   Welcome menu.
   ⊠ Close.
```
****Mode VIDEO FILE:****
```
_______________________________________________________________________________________

╭─ 1: Video Source ──────────────────────────────────────────────────────────────────────────╮
│ You must save the video at: Open Folder 📁  so that the program can detect and take        │
│ snapshots                                                                                  │
╰────────────────────────────────────────────────────────────────────────────────────────────╯
[?] To continue select an option.: 
 ❯ ➔ Continue
   ⏎ Return
   ⊠ Cancel

```
En este caso, la resolución está
determinada por la resolución del archivo de video. No es necesario
generar un video nuevo para obtener las imágenes necesarias para la
configuración, ya que se pueden usar snapshots del mismo video.


**Sesión de Pantalla:**

Una sesión de pantalla es un conjunto de sesiones de captura. Nos sirve
para separar diferentes conjuntos de capturas, lo cual es muy útil si
queremos realizar capturas en momentos distintos o probar diferentes
configuraciones de captura.

Menù Nueva Session de Pantalla:

**11: NEW SCREEN SESSION 🗂️  ✔️**
***


**Sesión de Capturas:**

El inicio y fin de una sesión de capturas están determinados por la
detección de una imagen previamente configurada en el programa para este
propósito. Según el proyecto, una sesión de pantalla puede contener un
número indefinido de sesiones de captura.

El proceso de captura de un sitio web puede funcionar en un bucle
continuo o con una duración previamente establecida. Este proceso se
basa en una función que monitorea un área definida, buscando la imagen
que hemos indicado como disparador. Al detectar dicha imagen, se inicia
la captura y se genera una ID de sesión única.

El proceso puede pausarse utilizando *Ctrl + Z* o detenerse
completamente con *Ctrl + C*.

****Panel de control de Projecto: IFT4 STARSHIP EXAMPLE .****

```
╭──────────── PROJECT OVERVIEW 🗃️  ───────────╮╭──────── VIDEO SCREEN RECORDING 📹  ─────────╮
│                                             ││                                             │
│   Language           EN                     ││   Required          False                   │
│   Name               IFT4_STARSHIP          ││   File name         0_acc_14-09-2024_ift…   │
│   Mode               WEB                    ││   Duration seconds  46.70                   │
│   Url                https://www.youtube…   ││   Resolution        (3840x2160)             │
│   Screen id          0_acc_14-09-2024_if…   ││   Fps               7.43                    │
│   Screen resolution  FOUR_K                 ││   Error message                             │
│   Process fps        7.43                   ││   Video             Open Video 🎬           │
│   Folder             Open Folder 📁         ││   Folder            Open Folder 📁          │
│                                             ││                                             │
│                                             ││                                             │
╰─────────────────────────────────────────────╯╰─────────────────────────────────────────────╯
╭───── START IMAGE SESSION INDICATOR 🖼️  ─────╮╭────── END IMAGE SESSION INDICATOR 🖼️ ───────╮
│                                             ││                                             │
│   Required            False                 ││   Required                False             │
│   File name           start image           ││   File name                                 │
│                       captures              ││   Resolution                                │
│   Resolution          (303, 301)            ││   Threshold similarity %  90.0              │
│   Threshold           90.0                  ││   Image                                     │
│   similarity %                              ││   Folder                  Open Folder 📁    │
│   Error message                             ││                                             │
│   Image               Open Image 🏞️         ││                                             │
│   Folder              Open Folder 📁        ││                                             │
│                                             ││                                             │
│                                             ││                                             │
╰─────────────────────────────────────────────╯╰─────────────────────────────────────────────╯
╭────── IMAGES OF CAPTURE INDICATORS 🖼️  ─────╮╭─────── AREA OF INDICATORS IMAGES 🔲  ───────╮
│                                             ││                                             │
│   Required                False             ││   Required             False                │
│   List triggers           []                ││   File name            area start session   │
│   Threshold similarity %  90.0              ││   Resolution file      (3840, 2160)         │
│   Folder                  Open Folder 📁    ││   Resolution area      456, 385             │
│                                             ││   Minimum resolution   303, 301             │
│                                             ││   area                                      │
│                                             ││   Error message                             │
│                                             ││   Image                Open Image 🏞️        │
│                                             ││   Folder               Open Folder 📁       │
│                                             ││                                             │
╰─────────────────────────────────────────────╯╰─────────────────────────────────────────────╯
╭────────── AREA OF COMPARISON 🔲  ───────────╮╭──────────── COLOR OF AREAS 🟢  ─────────────╮
│                                             ││                                             │
│   Required                False             ││   Required       False                      │
│   File name                                 ││   File name      area_color.png             │
│   Resolution file         (3840, 2160)      ││   Hsv color      (138, 81, 69)              │
│   Resolution area         63, 82            ││   Rgb color      (34, 177, 76)              │
│   Error message                             ││   Hex color      #22B14C                    │
│   Threshold difference %  5.0               ││   Error message                             │
│   Image                   Open Image 🏞️     ││   Image          Open Image 🏞️              │
│   Folder                  Open Folder 📁    ││   Folder         Open Folder 📁             │
│                                             ││                                             │
│                                             ││                                             │
│                                             ││                                             │
╰─────────────────────────────────────────────╯╰─────────────────────────────────────────────╯
╭──────────────────────────────────── SCREEN SESSION 📸  ────────────────────────────────────╮
│                                                                                            │
│   Session name              0_acc_14-09-2024_ift4_starship_web                             │
│   Current task              Main process: processing snapshot n° ➔ 6002                    │
│   Total captures files      585                                                            │
│   Elapse process percent %                                                                 │
│   Elapse process time       00:08:47                                                       │
│   Fps process               11.38                                                          │
│   Total sub session         1                                                              │
│   Updated at                UTC 03:56:32                                                   │
│   Folder                    Open Folder 📁                                                 │
│                                                                                            │
╰────────────────────────────────────────────────────────────────────────────────────────────╯

```

****Menu principal del modulo "Collector"****
```
[?] : 
 ❯ 1:  SELECT AN AUTOMATIC OPTION 🕹️
   2:  RELOAD SETTINGS 🔄
   3:  START MENU 🏁
   4:  MENU - VIDEO SCREEN RECORDING 📹  ✔️
   5:  MENU - START IMAGE SESSION INDICATOR 🖼️  ✔️
   6:  MENU - END IMAGE SESSION INDICATOR 🖼️  ✔️
   7:  MENU - IMAGES OF CAPTURE INDICATORS 🖼️  ✔️
   8:  MENU - AREA OF INDICATORS IMAGES 🔲  ✔️
   9:  MENU - AREA OF COMPARISON 🔲   ✔️
   10: MENU - COLOR OF AREAS 🟢  ✔️
   11: NEW SCREEN SESSION 🗂️  ✔️
   12: START CAPTURE PROCESS 📸

```
**Nota: Si una configuración necesaria no está
presente, los menús N°10 y N°11 no estarán disponibles.**

**Imagen de inicio de sesión:  
**Utilizando el video generado por el programa Foxy Collector,
capturaremos un snapshot del fotograma que contiene la imagen que
usaremos como desencadenante (trigger). Para esta tarea, recomiendo usar
VLC Media Player. Abrimos el snapshot en cualquier editor de imágenes y
recortamos la sección que deseamos utilizar. La forma de la imagen puede
ser cualquiera, aunque lo más sencillo es recortar un cuadrado o
rectángulo. El programa nos indicará dónde guardar esta imagen.****

<img src="https://raw.githubusercontent.com/FoxySoftware/FoxySoftware.github.io/main/resource/collector/vlc_snapshot.png" width="50%" />


****

**Panel de Imagen Indicadora de Inicio de Sesión**:  
Este panel muestra si la imagen de inicio está presente en la carpeta
designada. Si la imagen falta, el sistema indicará que es requerida.

El parámetro **Threshold** se puede ajustar en el **Menú N°5**. Este
parámetro define qué tan similar debe ser la imagen para considerarse
como la imagen de inicio de sesión, con un valor predeterminado de
**90%**.

###  5:  MENU - START IMAGE SESSION INDICATOR 🖼️  ✔️
```
_______________________________________________________________________________________

╭─ 1: Start Image Session Indicator Preparation ─────────────────────────────────────────────╮
│ We will use this video to obtain the necessary snapshots to configure the system. To       │
│ extract these snapshots, we recommend using VLC Media Player Open Video 🎬                 │
╰────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ 2: Image Selection ───────────────────────────────────────────────────────────────────────╮
│ Play the video in VLC Media Player and pause at the exact moment where you want to capture │
│ the image that will mark the start of the process and session. This image is crucial as it │
│ will trigger the beginning of the automated capture.                                       │
╰────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ 3: Image Cropping ────────────────────────────────────────────────────────────────────────╮
│ Once you've captured the image, you may need to crop it to include only the specific       │
│ portion that is representative and unique. On Windows, you can use Paint to perform this   │
│ cropping. If you're on Mac OS or Linux, use any available image editor that offers similar │
│ functions.                                                                                 │
╰────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ 4: Saving the Image ──────────────────────────────────────────────────────────────────────╮
│ Save the cropped image in the folder designated for this purpose. The path to save the     │
│ image is: Open Folder 📁                                                                   │
╰────────────────────────────────────────────────────────────────────────────────────────────╯
[?] To continue select an option.: 
 ❯ ➤ Continue
   ⏎ Return to the Main Menu
   Change minimum similarity threshold. The current value is 90.0 %
   Welcome menu.
   ⊠ Close.

```

Además, la resolución de la imagen debe ser igual o
inferior a la resolución del proyecto.

<img src="https://raw.githubusercontent.com/FoxySoftware/FoxySoftware.github.io/main/resource/collector/start_image_session_red.png" width="50%" />
<img src="https://raw.githubusercontent.com/FoxySoftware/FoxySoftware.github.io/main/resource/collector/start_image_panel_green.png" width="50%" />


Haciendo Ctrl + Click en los enlaces podemos abrir la
imagen y la carptea donde colocar el archivo.

****Imagen de Fin de Sesión:****

La imagen de fin de sesión es opcional. Sirve para indicar el cierre de
una sesión de capturas y realizar una captura de pantalla en el momento
de detención.

![](Pictures/100000010000041E000000174B958E7E.png){width="6.6929in"
height="0.1457in"}

Cuando se cierra una sesión, el programa tomará una nueva captura solo
si detecta nuevamente la imagen de inicio de sesión, repitiendo el
proceso de forma sucesiva hasta que el usuario decida terminarlo.

**Panel de Imagen Indicadora de **Fin** de Sesión:**

![](Pictures/10000001000001E400000137DC093E11.png){width="2.9008in"
height="1.8638in"}

**Imágenes Indicadoras de Captura:  
**Tanto la imagen utilizada para indicar el inicio como la del fin de
una sesión sirven para marcar una captura. Sin embargo, si entre el
inicio y el fin de la sesión deseamos tomar capturas adicionales, es
posible definir un conjunto de imágenes que se utilizarán para indicar
la toma de estas capturas durante la sesión. Incluso, esta imagen podría
ser la misma que usamos para iniciar la sesión, dependiendo de lo que se
quiera lograr.****

![](Pictures/100000010000041E00000018CDC17B41.png){width="6.6929in"
height="0.152in"}

![](Pictures/100000010000021500000123CF76D6D2.png){width="3.8181in"
height="2.0846in"}

****Área de Imágenes Indicadoras****:  
Usando cualquier snapshot del video generado por ****Foxy Collector****,
se debe dibujar un rectángulo en el área de la imagen donde podrían
aparecer las imágenes indicadoras, utilizando cualquier editor de
imágenes. Esta área puede abarcar toda la pantalla, pero para mejorar el
rendimiento del proceso de captura, es recomendable ajustarla a una
sección específica.****

![](Pictures/100000010000041E0000001741E09B9B.png){width="6.6929in"
height="0.1457in"}****

El color por defecto para dibujar este cuadrado/rectángulo es **RGB (34,
177, 76)**. Puedes copiar el color de la imagen ubicada en la carpeta
indicada por el panel.

![](Pictures/100000010000041E00000017ED9A4938.png){width="6.6929in"
height="0.1457in"}

Si necesitas cambiar el color, simplemente reemplaza el color de la
imagen por otro. Esto puede ser útil si la página web o el video utiliza
el mismo color en sus interfaces.

**La resolución mínima** está determinada por la resolución más grande
de las imágenes indicadoras.

![](Pictures/10000001000001EA000001407F3C561C.png){width="2.9992in"
height="1.9583in"}![](Pictures/10000001000001EA00000123C5029E92.png){width="3.2937in"
height="1.9563in"}

****Área de Comparación****:  
Esta área no es requerida para iniciar el proceso de capturas, pero
puede ser muy útil si deseamos realizar capturas cuando se detecten
cambios en una sección específica o en toda la pantalla. Al igual que
con el área de imágenes indicadoras, dibuja un rectángulo/cuadro en el
área donde deseas observar cambios. El sistema tomará un screenshot de
toda la pantalla cuando se detecte un cambio en esa área.****

![](Pictures/100000010000041E000000167C7CFA0F.png){width="6.6929in"
height="0.1398in"}****

El valor del parámetro **\"Threshold Difference\"** es ajustable en el
**Menú **9****. El valor predeterminado es **5%**, lo que indica que se
tomará una captura de pantalla si el cambio detectado entre la imagen
actual y la del fotograma anterior es igual o mayor al 5%.

![](Pictures/1000000100000215000001231E268665.png){width="3.6283in"
height="1.9811in"}

Start Capture Process:

Podemos definir una duración en minutos y segundos, o establecer una
duración indefinida ingresando 0.

![](Pictures/1000000100000417000000170CC3ECC8.png){width="6.6929in"
height="0.1465in"}![](Pictures/100000010000047A000000A8635828D7.png){width="6.6929in"
height="0.9807in"}

Panel of Capture Process (SCREEN SESSION)

![](Pictures/10000001000003EF0000016F8510F1EE.png){width="6.6929in"
height="2.439in"}

**Session Name:** Nombre de la sesión actual.

**Current Task:** El sistema mostrará el nombre de la tarea en curso
para mayor claridad durante el proceso.

**Total Captures Files:** Número total de capturas obtenidas en tiempo
real.

**Elapsed Process Percent:** Si se ha definido una duración para el
proceso o se está procesando un archivo de video, indica el porcentaje
de progreso.

**FPS Process:** Número de fotogramas analizados por segundo.

**Updated At:** Hora de la última actualización de la pantalla, mostrada
en UTC 0. Es posible que debas ajustar esta hora según tu zona horaria.

**Folder:** Carpeta donde se almacenan las capturas.