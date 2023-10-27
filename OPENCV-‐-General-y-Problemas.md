OPENCV

![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/32/OpenCV_Logo_with_text_svg_version.svg/800px-OpenCV_Logo_with_text_svg_version.svg.png)

Empezando por el opencv, se tratara de resolver varios problemas y mejorar el programa. El programa utilizaba solo reconocimiento por color. (test_camera.py). El cual el opencv tendría problemas de delay de unos segundos pero con los casi 60 frames por segundos a la hora de mostrar el video en tiempo real, y aun mas agregando otras funciones al programa, de unos 5 segundos y con 10 frames por segundo o menos.
También durante la competencia ocurrió un problema que no reconocía la cámara, este problema aun hay que investigarlo que lo causaría
Si no funciona el programa o no hace nada en la consola de comandos poner esto: sudo /etc/init.d/motion stop.

6 de Octubre de 2023

Para mejorar la velocidad de la cámara:

https://www.educative.io/answers/how-to-capture-a-single-photo-with-webcam-using-opencv-in-python
no hay mucha diferencia, pero lo utilizó para poder ver que es lo que genera el primer delay, el cual se podría concluir que el delay general aparte del peso del test_camera aunque sea pequeño el peso afectaba un poco  además también afecta el tipo y versión de cámara.

Hoy hare investigaciones sobre si hay mejor opciones además de grabación del video a tiempo real, y también detección de objetos para no depender de solo los colores.