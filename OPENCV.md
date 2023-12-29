# OPENCV

![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/32/OpenCV_Logo_with_text_svg_version.svg/800px-OpenCV_Logo_with_text_svg_version.svg.png)

### ¿Qué es?
Es una biblioteca de código abierto que contiene implementaciones que abarcan más de 2500 algoritmos. Además, está especializada en el sistema de visión artificial y [machine learning](https://medium.com/datos-y-ciencia/introduccion-al-machine-learning-una-gu%C3%ADa-desde-cero-b696a2ead359).

**Algunos de los usos posibles**

* Reconocimiento facial
* Reconocimiento de gestos
* Detección de objetos
* Video tracking
* Clasificación y conteo de vehículos
* Velocidad de desplazamiento

### Instalación

Opencv se lo puedo instalar en el CMD (símbolo de sistema) o en la terminal de cualquier aplicación de programación con el siguiente comando:

`pip install opencv-python`
### Tutoriales

https://docs.opencv.org/4.x/d9/df8/tutorial_root.html

### Getting Started con imagenes

```python
import cv2 as cv

img = cv.imread(cv.samples.findFile("starry_night.jpg"))

cv.imshow("Display window", img)
k = cv.waitKey(0)

if k == ord("s"):
    cv.imwrite("starry_night.png", img)
```
### Explicacion

Como primer paso, se importa la biblioteca Python OpenCV. La forma correcta de hacerlo es asignarle adicionalmente el nombre cv , que se utiliza a continuación para hacer referencia a la biblioteca.
```python
import cv2 as cv
```
Ahora, analicemos el código principal. Como primer paso, leemos la imagen "starry_night.jpg" de las muestras de OpenCV. Para hacerlo, una llamada a la función [cv.imread](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga288b8b3da0892bd651fce07b3bbd3a56) carga la imagen usando la ruta del archivo especificada por el primer argumento. El segundo argumento es opcional y especifica el formato en el que queremos la imagen. Esto podría ser:

* IMREAD_COLOR carga la imagen en formato BGR de 8 bits. Este es el valor predeterminado que se utiliza aquí.
* IMREAD_UNCHANGED carga la imagen tal cual (incluido el canal alfa si está presente)
* IMREAD_GRAYSCALE carga la imagen como de intensidad

Después de leer la imagen, los datos se almacenarán en un objeto [cv::Mat](https://docs.opencv.org/3.4/d3/d63/classcv_1_1Mat.html):
```python
img = cv.imread(cv.samples.findFile("starry_night.jpg"))
```
Luego, la imagen se muestra usando una llamada a la función [cv.imshow](https://docs.opencv.org/3.4/d7/dfc/group__highgui.html#ga453d42fe4cb60e5723281a89973ee563) . El primer argumento es el título de la ventana y el segundo argumento es el objeto [cv::Mat](https://docs.opencv.org/3.4/d3/d63/classcv_1_1Mat.html) que se mostrará:

Como queremos que nuestra ventana se muestre hasta que el usuario presione una tecla (de lo contrario, el programa finalizaría demasiado rápido), usamos la función [cv.waitKey](https://docs.opencv.org/3.4/d7/dfc/group__highgui.html#ga5628525ad33f52eab17feebcfba38bd7) cuyo único parámetro es cuánto tiempo debe esperar una entrada del usuario (medida en milisegundos). Cero significa esperar para siempre. El valor de retorno es la tecla que se presionó.

```python
cv.imshow("Display window", img)
k = cv.waitKey(0)
```

Al final, la ventana imagen se escribe en un archivo si la tecla presionada fue la tecla "s". Para esto se llama a la función [cv.imwrite](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#gabbc7ef1aa2edfaa87772f1202d67e0ce) que tiene la ruta del archivo y el objeto [cv::Mat](https://docs.opencv.org/3.4/d3/d63/classcv_1_1Mat.html) como argumento.

```python
if k == ord("s"):
    cv.imwrite("starry_night.png", img)
```
`https://docs.opencv.org/4.x/db/deb/tutorial_display_image.html` Tutorial

### Capturar vídeo desde la cámara

A menudo, tenemos que capturar transmisiones en vivo con una cámara. OpenCV proporciona una interfaz muy sencilla para hacer esto. Capturemos un video de la cámara (estoy usando la cámara web incorporada en mi computadora portátil), convirtámoslo en video en escala de grises y mostrémoslo. Sólo una tarea sencilla para empezar.

Para capturar un video, necesita crear un objeto VideoCapture . Su argumento puede ser el índice del dispositivo o el nombre de un archivo de vídeo. Un índice de dispositivo es solo el número para especificar qué cámara. Normalmente se conectará una cámara (como en mi caso). Entonces simplemente paso 0 (o -1). Puede seleccionar la segunda cámara pasando 1 y así sucesivamente. Después de eso, puedes capturar frame por frame.

```python
import numpy as np
import cv2 as cv

cap = [cv.VideoCapture](0)

if not cap.isOpened():
    print("Cannot open camera")
    exit()

while True:
    # Captura frame por frame
    ret, frame = cap.read()

    # si el marco se lee correctamente, ret es Verdadero
    if not ret:
        print("Can't receive frame (stream end?). Exiting ...")
        break

    # Nuestras operaciones en el marco vienen aquí.
    gray = cv.cvtColor(frame, cv.COLOR_BGR2GRAY)

    # Mostrar el cuadro resultante
    cv.imshow('frame', gray)
    if cv.waitKey(1) == ord('q'):
        break

# Cuando todo esté hecho, libera la captura.
cap.release()
cv.destroyAllWindows()
```
### Reproducir vídeo desde archivo
Reproducir un video desde un archivo es lo mismo que capturarlo desde una cámara, simplemente cambie el índice de la cámara a un nombre de archivo de video. Además, mientras muestra el marco, utilice el tiempo adecuado para [cv.waitKey()](https://docs.opencv.org/4.x/d7/dfc/group__highgui.html#ga5628525ad33f52eab17feebcfba38bd7). Si es demasiado bajo, el vídeo será muy rápido y si es demasiado alto, el vídeo será lento (bueno, así es como puedes mostrar vídeos en cámara lenta). 25 milisegundos estarán bien en casos normales.

```python
import numpy as np
import cv2 as cv

 #se añade el nombre del video se quiera poner, tiene que estar en la misma carpeta que el programa o de lo contrario colocar el path o path relativo
cap = cv.VideoCapture('vtest.avi')

while cap.isOpened():
    ret, frame = cap.read()
    # si el marco se lee correctamente, ret es Verdadero

    if not ret:
        print("Can't receive frame (stream end?). Exiting ...")
        break

    gray = cv.cvtColor(frame, cv.COLOR_BGR2GRAY)
    cv.imshow('frame', gray)

    if cv.waitKey(1) == ord('q'):
        break

cap.release()
cv.destroyAllWindows()
```

### Guardar un vídeo

Entonces capturamos un video y lo procesamos frame por frame, y queremos guardar ese video. Para imágenes, es muy simple: solo usa [cv.imwrite()](https://docs.opencv.org/4.x/d4/da8/group__imgcodecs.html#gabbc7ef1aa2edfaa87772f1202d67e0ce). Aquí hace falta un poco más de trabajo.

Esta vez creamos un objeto VideoWriter . Deberíamos especificar el nombre del archivo de salida (por ejemplo: salida.avi). Luego debemos especificar el código FourCC (detalles en el siguiente párrafo). Luego se debe pasar el número de fotogramas por segundo (fps) y el tamaño del fotograma. Y el último es la bandera isColor . Si es así True, el codificador espera un marco de color; de lo contrario, funciona con un marco en escala de grises.

[FourCC](https://en.wikipedia.org/wiki/FourCC) es un código de 4 bytes que se utiliza para especificar el códec de vídeo. La lista de códigos disponibles se puede encontrar en [fourcc.org](https://fourcc.org/codecs.php) . Depende de la plataforma. Los siguientes códecs funcionan bien para mí.

En Fedora: DIVX, XVID, MJPG, X264, WMV1, WMV2. (XVID es más preferible. MJPG da como resultado un vídeo de gran tamaño. X264 proporciona un vídeo de muy pequeño tamaño)
En Windows: DIVX (Más por probar y agregar)
En OSX: MJPG (.mp4), DIVX (.avi), X264 (.mkv).

El código FourCC se pasa como `cv.VideoWriter_fourcc('M','J','P','G') or cv.VideoWriter_fourcc(*'MJPG')` para MJPG.

El siguiente código captura desde una cámara, voltea cada frame en dirección vertical y guarda el video.

```python
import numpy as np
import cv2 as cv

cap = cv.VideoCapture(0)

# Definir el codec y crear el objeto VideoWriter
fourcc = cv.VideoWriter_fourcc(*'XVID')
out = cv.VideoWriter('output.avi', fourcc, 20.0, (640,  480))

while cap.isOpened():
    ret, frame = cap.read()
    if not ret:
        print("Can't receive frame (stream end?). Exiting ...")
        break

    frame = cv.flip(frame, 0)

    # escribe el fotograma invertido
    out.write(frame)
    cv.imshow('frame', frame)
    if cv.waitKey(1) == ord('q'):
        break

# Liberar todo si el trabajo está terminado.
cap.release()
out.release()
cv.destroyAllWindows()
```
`https://docs.opencv.org/4.x/dd/d43/tutorial_py_video_display.html` Tutorial

##  Documentación

Empezando por el opencv, se tratara de resolver varios problemas y mejorar el programa. El programa utilizaba solo reconocimiento por color. (test_camera.py). El cual el opencv tendría problemas de delay de unos segundos pero con los casi 60 frames por segundos a la hora de mostrar el video en tiempo real, y aun mas agregando otras funciones al programa, de unos 5 segundos y con 10 frames por segundo o menos.
También durante la competencia ocurrió un problema que no reconocía la cámara, este problema aun hay que investigarlo que lo causaría
Si no funciona el programa o no hace nada en la consola de comandos poner esto: sudo /etc/init.d/motion stop.

6 de Octubre de 2023

Para mejorar la velocidad de la cámara:

https://www.educative.io/answers/how-to-capture-a-single-photo-with-webcam-using-opencv-in-python
no hay mucha diferencia, pero lo utilizó para poder ver que es lo que genera el primer delay, el cual se podría concluir que el delay general aparte del peso del test_camera aunque sea pequeño el peso afectaba un poco  además también afecta el tipo y versión de cámara.

Hoy hare investigaciones sobre si hay mejor opciones además de grabación del video a tiempo real, y también detección de objetos para no depender de solo los colores.

Se encontró información sobre detección de objetos:

https://pyimagesearch.com/2018/07/30/opencv-object-tracking/

[youtube/watch?v=O3b8lVF93jU](https://youtu.be/O3b8lVF93jU?si=sH49dMw-7d-jrKX5)

Del cual por ahora solo se utilizo un filtro para poder captar los objetos en movimiento.

13 de Octubre de 2023

Threshold simple

La técnica básica de thresholding es el thresholding Binario. Para cada píxel, se aplica el mismo valor de threshold. Si el valor del píxel es menor que el threshold, se establece en 0; de lo contrario, se establece en un valor máximo.
Las diferentes Técnicas de thresholding Simple son: 
 
⦁	cv2.THRESH_BINARY : si la intensidad del píxel es mayor que el umbral establecido, el valor se establece en 255; de lo contrario, se establece en 0 (negro).

⦁	cv2.THRESH_BINARY_INV : Caso invertido u opuesto de cv2.THRESH_BINARY.

⦁	cv.THRESH_TRUNC : si el valor de intensidad del píxel es mayor que el umbral, se trunca al umbral. Los valores de píxeles están configurados para que sean los mismos que el umbral. Todos los demás valores siguen siendo los mismos.

⦁	cv.THRESH_TOZERO : La intensidad de los píxeles se establece en 0, para todos los píxeles, menos que el valor umbral.

⦁	cv.THRESH_TOZERO_INV : Caso invertido u opuesto de cv2.THRESH_TOZERO.

Pruebas de recorte de imagen de zonas especificas que se necesitan (pruebas)
Estuve probando como recortar zonas especificas de la imagen que quiero hasta ahora de imágenes, en el programa de pruebas.py se puede observar  el programa que se utilizo. 
Por las dudas, todo es en pixeles
C = Img[Filas , Columnas]

Bibliografía del día

https://www.geeksforgeeks.org/python-thresholding-techniques-using-opencv-set-1-simple-thresholding/ (thresholding)

https://docs.opencv.org/4.x/d3/df2/tutorial_py_basic_ops.html (recorte de imágenes)

27 de Octubre de 2023

hoy aparte de pasar toda la documentacion a la wiki se investigo y realizo el suavizado o 2D de laimagen para mejor reconocimiento de la imagen (smoothing_image.py)

https://docs.opencv.org/4.x/d4/d13/tutorial_py_filtering.html

https://pyimagesearch.com/2021/04/28/opencv-smoothing-and-blurring/

original

![](https://world-robot-olympiad-association.github.io/future-engineers-gs/img/fe-001-both-roi.png)

suavizado

![](https://world-robot-olympiad-association.github.io/future-engineers-gs/img/fe-001-both-median.png)

Domingo 17 de Diciembre

se finalizo el programa de [color](https://github.com/jose-creator/Documentation/blob/main/Opencv/color) del cual este captura objetos a través de 
colores y les dibuja un recuadro y les obtiene su respectivo centro, dentro del programa estarán todas las partes explicadas.

Aquí están los upper y lower utilizados en el programa para detectar cada color

```python
#rojo
lower_r=np.array([150,142,7])   
upper_r=np.array([179,255,255])

#verde
lower_g=np.array([56,36,26]
upper_g=np.array([88,255,255])
```
cualquier cosa pueden obtener colores a traves de este codigo [track](https://github.com/jose-creator/WRO_IITA_Sa./blob/main/wro2023FE-IITA011/track.py)

del cual moveran las barras para obetener que color quieren que solo se vea, y los tres primero numero los colocaran en upper, y los 3 ultimos en lower