En este ejercicio se quiere reconstruir una escena 3D empleando las imágenes capturadas por un robot equipado con un sistema de cámaras estéreo. El proceso de reconstrucción y el código generado se estructuran en varias fases descritas a continuación:

![Screenshot from 2024-04-01 20-42-33](https://github.com/JavierBerna/vision-robotica/assets/10074581/5d220330-e658-49fb-8e43-774c88264018)

# 1. Preprocesamiento: 
Se elige como referencia la imagen de la cámara izquierda y se buscan puntos de interés en ella, primero aplico un filtro bilateral con opencv, despues paso la imagen a blanco y negro y aplico un filtro Canny para la detección de bordes.

# 2. Retroproyección: 
Utilizando los metodos ofrecidos por la API retroproyecto el punto a un espacio 3D, este punto junto con el centro optico de la cámara define el rayo de retroproyección. 

# 3. Geometría Epipolar: 
Para reducir el tiempo de busqueda del punto correspondiente en la camara derecha se utiliza la linea epipolar, añadiendo un pequeño margen de seguridad para buscar el punto.

# 4. Correspondencia de Puntos: 
Ahora ya tenemos el punto izquierdo y la banda epipolar donde queremos buscar su correspondencia, para buscarla utilizamos la función matchTemplate de OpenCV con la métrica CCORR_NORMED. El punto con mayor correlación indica la mejor correspondencia y se retroproyecta en la siguiente etapa.

# 5. Retroproyección Final: 
Con el punto de mejor correspondencia en la cámara derecha, se repite el proceso de retroproyección para obtener un nuevo punto 3D, esta vez desde la perspectiva de la cámara derecha.

# 6. Triangulación: 
Utilizando el origen de la camara derecha podemos obtener también su rayo de retroproyección para ese punto. Obteniendo el punto medio entre ambos rayos de retroproyección definimos nuestro punto triangulado en 3D. Para la obtención de este punto he definido un sistema Ax=b y lo he resuelto por el metodo de minimos cuadrados.

# 7. Visualización de Resultados: 
Finalmente, los puntos 3D obtenidos se representan en el espacio 3D de la plataforma, coloreando cada punto según las coordenadas de la imagen original. También he tenido que escalar un poco los puntos para su correcta visualización.
![Screenshot from 2024-04-01 20-43-57](https://github.com/JavierBerna/vision-robotica/assets/10074581/4e0d8d78-de9c-4c48-8284-611e53d6e0a0)

# 8. Video
[3D](https://youtu.be/MrDNERXIr34?si=1RISpaEkt_GZQmpM)
[![3D](http://img.youtube.com/vi/MrDNERXIr34?si=1RISpaEkt_GZQmpM/0.jpg)](https://youtu.be/MrDNERXIr34?si=1RISpaEkt_GZQmpM "3D")
