6 de Octubre 2023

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