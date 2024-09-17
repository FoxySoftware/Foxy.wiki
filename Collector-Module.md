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
# Module "Collector" Documentation

### Main Objective:

The primary purpose of the **Collector Module** is to obtain screenshots.

The software provides an interface that guides us through the process and allows us to monitor the variables or properties of the project. You can obtain screenshots from websites and video files.

---

```
The primary purpose of the "Collector Module" is to obtain screenshots.

The software offers an interface that guides us through the process and allows us
to monitor the variables or properties of the project.

We can obtain screenshots from websites and video files.
```

---

### Start Menu:

```
[?] Start 🏁: 
 ❯ Change Language.
   New Project.
   Continue with an Existing Project.
```

---

### Web & Video File Mode

```
[?] Type a name for the project: CRASH GAME
[?] Select a source: 
   Use a video file to extract images
 ❯ Use a web page to extract images
```

#### **Web Mode:**

You can use any website that does not require authentication. If the website is YouTube, the software maximizes the screen and plays the video.

It's possible to select a maximum resolution of 5K (5120 pixels wide by 2880 pixels tall). This allows more content to be loaded from a website or text to be rendered with a higher pixel count, improving the OCR process results.

Once the project name, website, and resolution are entered, the program asks how long you want the video to last to take screenshots for configuration purposes.

---

1. **Selection of Virtual Screen Resolution**:  
   A lower resolution increases FPS in all image detection and capture processes but reduces the accuracy of optical character recognition. A 4K resolution (3840x2160) is recommended for most requirements.

2. **Preparing the Screen Recording**:  
   We will record the screen of the selected website. Adjust the recording duration as needed to capture the initial images of interest on the website. Ensure the recording time is sufficient to capture all relevant information.

```
[?] Select the virtual screen resolution to be used throughout the project.: 
 ❯ FOUR K: 3840 x 2160
   FULL HD: 1920 x 1080
   TWO K: 2560 x 1440
   FIVE K: 5120 x 2880
   ⏎ Return to the Main Menu
   Welcome menu.
   ⊠ Close.
```

---

### **Video File Mode**:

```
╭─ 1: Video Source ──────────────────────────────────────────────────────────────────────────╮
│ You must save the video at: Open Folder 📁  so that the program can detect and take        │
│ snapshots                                                                                  │
╰────────────────────────────────────────────────────────────────────────────────────────────╯

[?] To continue select an option.: 
 ❯ ➔ Continue
   ⏎ Return
   ⊠ Cancel
```

In this case, the resolution is determined by the resolution of the video file. There is no need to generate a new video to get the images required for configuration, as snapshots of the same video can be used.

---

### **Screen Session:**

A screen session is a set of capture sessions. It helps separate different sets of captures, which is useful if you want to take screenshots at different times or test different capture configurations.

#### **New Screen Session Menu:**

**11: NEW SCREEN SESSION 🗂️  ✔️**

---

### **Capture Session:**

The start and end of a capture session are determined by detecting a previously configured image in the program for this purpose. Depending on the project, a screen session can contain an unlimited number of capture sessions.

The process of capturing a website can operate in a continuous loop or for a pre-established duration. This process monitors a defined area, looking for the image set as a trigger. Upon detecting the image, the capture begins, and a unique session ID is generated.

The process can be paused using *Ctrl + Z* or completely stopped with *Ctrl + C*.

---

### **Project Control Panel: IFT4 STARSHIP EXAMPLE**:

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
╰─────────────────────────────────────────────╯╰─────────────────────────────────────────────╯
```

---

### Main Menu for "Collector" Module:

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

---

**Note**: If a required configuration is not present, menus #10 and #11 will not be available.

# Imagen de inicio de sesión

Utilizando el video generado por el programa Foxy Collector, capturaremos un snapshot del fotograma que contiene la imagen que usaremos como desencadenante (trigger). Para esta tarea, recomiendo usar VLC Media Player. Abrimos el snapshot en cualquier editor de imágenes y recortamos la sección que deseamos utilizar. La forma de la imagen puede ser cualquiera, aunque lo más sencillo es recortar un cuadrado o rectángulo. El programa nos indicará dónde guardar esta imagen.

![vlc_snapshot](https://raw.githubusercontent.com/FoxySoftware/FoxySoftware.github.io/main/resource/collector/vlc_snapshot.png)

## Panel de Imagen Indicadora de Inicio de Sesión

Este panel muestra si la imagen de inicio está presente en la carpeta designada. Si la imagen falta, el sistema indicará que es requerida.

El parámetro **Threshold** se puede ajustar en el **Menú N°5**. Este parámetro define qué tan similar debe ser la imagen para considerarse como la imagen de inicio de sesión, con un valor predeterminado de **90%**.

### 5: MENU - START IMAGE SESSION INDICATOR 🖼️ ✔️

```plaintext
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

Además, la resolución de la imagen debe ser igual o inferior a la resolución del proyecto.

![start_image_session](https://raw.githubusercontent.com/FoxySoftware/FoxySoftware.github.io/main/resource/collector/start_image_session_red.png)
![start_image_panel](https://raw.githubusercontent.com/FoxySoftware/FoxySoftware.github.io/main/resource/collector/start_image_panel_green.png)

Haciendo Ctrl + Click en los enlaces podemos abrir la imagen y la carpeta donde colocar el archivo.

## Imagen de Fin de Sesión

La imagen de fin de sesión es opcional. Sirve para indicar el cierre de una sesión de capturas y realizar una captura de pantalla en el momento de detención.

### 6: MENU - END IMAGE SESSION INDICATOR 🖼️ ✔️

Cuando se cierra una sesión, el programa tomará una nueva captura solo si detecta nuevamente la imagen de inicio de sesión, repitiendo el proceso de forma sucesiva hasta que el usuario decida terminarlo.

## Panel de Imagen Indicadora de Fin de Sesión

![end_image_session](https://raw.githubusercontent.com/FoxySoftware/FoxySoftware.github.io/main/resource/collector/end_image_session_green.png)

## Imágenes Indicadoras de Captura

Tanto la imagen utilizada para indicar el inicio como la del fin de una sesión sirven para marcar una captura. Sin embargo, si entre el inicio y el fin de la sesión deseamos tomar capturas adicionales, es posible definir un conjunto de imágenes que se utilizarán para indicar la toma de estas capturas durante la sesión. Incluso, esta imagen podría ser la misma que usamos para iniciar la sesión, dependiendo de lo que se quiera lograr.

### 7: MENU - IMAGES OF CAPTURE INDICATORS 🖼️ ✔️

![images_capture_indicators](https://raw.githubusercontent.com/FoxySoftware/FoxySoftware.github.io/main/resource/collector/images_capture_indicators_with_one.png)

## Área de Imágenes Indicadoras

Usando cualquier snapshot del video generado por **Foxy Collector**, se debe dibujar un rectángulo en el área de la imagen donde podrían aparecer las imágenes indicadoras, utilizando cualquier editor de imágenes. Esta área puede abarcar toda la pantalla, pero para mejorar el rendimiento del proceso de captura, es recomendable ajustarla a una sección específica.

### 8: MENU - AREA OF INDICATORS IMAGES 🔲 ✔️

El color por defecto para dibujar este cuadrado/rectángulo es **RGB (34, 177, 76)**. Puedes copiar el color de la imagen ubicada en la carpeta indicada por el panel.

![area_of_indicators_images](https://raw.githubusercontent.com/FoxySoftware/FoxySoftware.github.io/main/resource/collector/area_of_indicators_images_red.png)

La resolución mínima está determinada por la resolución más grande de las imágenes indicadoras.

### 10: MENU - COLOR OF AREAS 🟢 ✔️

Si necesitas cambiar el color, simplemente reemplaza el color de la imagen por otro. Esto puede ser útil si la página web o el video utiliza el mismo color en sus interfaces.

![color_of_areas](https://raw.githubusercontent.com/FoxySoftware/FoxySoftware.github.io/main/resource/collector/color_of_areas.png)

## Área de Comparación

Esta área no es requerida para iniciar el proceso de capturas, pero puede ser muy útil si deseamos realizar capturas cuando se detecten cambios en una sección específica o en toda la pantalla. Al igual que con el área de imágenes indicadoras, dibuja un rectángulo/cuadro en el área donde deseas observar cambios. El sistema tomará un screenshot de toda la pantalla cuando se detecte un cambio en esa área.

### 9: MENU - AREA OF COMPARISON 🔲 ✔️

El valor del parámetro **Threshold Difference** es ajustable en el **Menú 9**. El valor predeterminado es **5%**, lo que indica que se tomará una captura de pantalla si el cambio detectado entre la imagen actual y la del fotograma anterior es igual o mayor al 5%.

![comparison_area](https://raw.githubusercontent.com/FoxySoftware/FoxySoftware.github.io/main/resource/collector/comparison_area_emty_default_no_required.png)

## Start Capture Process

Podemos definir una duración en minutos y segundos, o establecer una duración indefinida ingresando 0.

```plaintext
❯ 12: START CAPTURE PROCESS 📸

Set the desired capture process duration in minutes and seconds.
For example, 5.30 means 5 minutes and 30 seconds, or enter 0 for an indefinite 
value.

[?] Enter a value to set the duration of the capture process.: 
```

## Panel of Capture Process (SCREEN SESSION)

```plaintext
╭────────────────────────────── SCREEN SESSION 📸  ──────────────────────────────╮
│                                                                                │
│   Session name              0_acc_14-09-2024_ift4_starship_web                 │
│   Current task              Main process: processing snapshot n° ➔ 6002        │
│   Total captures files      585                                                │
│   Elapse process percent %                                                     │
│   Elapse process time       00:08:47                                           │
│   Fps process               11.38                                              │
│   Total  sessions           1                                                  │
│   Updated at                UTC 03:56:32                                       │
│   Folder                    Open Folder 📁                                     │
╰────────────────────────────────────────────────────────────────────────────────╯
```

- **Session Name:** Nombre de la sesión actual.
- **Current Task:** El sistema mostrará el nombre de la tarea en curso para mayor claridad durante el proceso.
- **Total Captures Files:** Número total de capturas obtenidas en tiempo real.
- **Elapsed Process Percent:** Si se ha definido una duración para el proceso o se está procesando un archivo de video, indica el porcentaje de progreso.
- **FPS Process:** Número de fotogramas analizados por segundo.
- **Updated At:** Hora de la última actualización de la pantalla, mostrada en UTC 0. Es posible que debas ajustar esta hora según tu zona horaria.
- **Folder:** Carpeta donde se almacenan las capturas.