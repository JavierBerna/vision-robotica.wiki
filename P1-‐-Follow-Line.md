# 1. Introducción
En esta practica el objetivo es desarrollar un sistema capaz de seguir una línea roja utilizando procesamiento de imágenes y técnicas de control automático. Se implementa un controlador Proporcional-Derivativo (PD) para ajustar la velocidad lineal y angular del robot de acuerdo con su posición relativa a la línea. Para guiar al robot nos valdremos solo de la imagen obtenida con ```HAL.getImage()```.

# 2. Detección de la línea roja
Para detectar la línea roja primero he convertido la imagen al espacio de color HSV, y he aplicado una mascara de color rojo. Se puede elegir el rango adecuado para el color rojo utilizando herramientas como [colorpicker.me](https://colorpicker.me/#200000).

# 3. Centroide
## 3.1 Sacando el centroide
El centroide de la línea roja se calcula utilizando los momentos de la imagen obtenida después de aplicar la máscara de color rojo. Este centroide sirve como referencia para determinar la posición de la línea respecto al centro de la imagen.  
Primero se obtienen los contornos con la funciones de opencv ```cv2.findContours``` y de los contornos me he quedado con el de mayor area para sacar su centroide.
![image](https://github.com/JavierBerna/vision-robotica/assets/10074581/3df57071-599b-4092-ac63-7ec5b5ac28d1)
![image](https://github.com/JavierBerna/vision-robotica/assets/10074581/6e337736-14bf-4b4b-9ae1-a5e72db3af7b)

## 3.2 Zona de interes
El centroide obtenido con el metodo anterior quedaba muy centrado en la linea roja lo que añadia inestabilidad, sobretodo en las curvas. Por lo que he definido una región de interés (ROI) en la parte central de la imagén, de esta forma se obtiene un centroide más alejado.

![Screenshot from 2024-03-03 23-32-34](https://github.com/JavierBerna/vision-robotica/assets/10074581/d5f46a73-86bd-42a8-98b6-3839277e02f9)

# 4. PD
He definido dos PDs para la realización de la practica, uno para el control angular y otro para el lineal.
## 4.1 Control de Velocidad Angular
El PD de velocidad angular recibe como entrada el centroide, calcula su distancia al centro de la imagen y normaliza dividiendo entre 100 para obtener el error normalizado que utilizare en el PD. A la salida del PD le he aplicado un umbral y si el giro va a ser muy pequeño no lo realizo, esto hace que el movimiento del coche sea más estable.

## 4.2 Control de Velocidad Lineal
La entrada del PD de velocidad lineal es el valor absoluto de la velocidad angular, la cual utilizo como el error para calcular la parte P y D. Para ajustar la velocidad he definido 2 umbrales, uno para la aceleración maxima y otro para la aceleración normal, utilizando estos umbrales y la ultima velocidad registrada he definido 5 estados: Aceleracion maxima, Frenado maximo, Frenado medio, Aceleracion media y Mantener velocidad. Se aplica un multiplicador distinto a la salida del PD tanto a la aceleración como al frenado dependiendo del estado, y el estado se decide según la ultima velocidad registrado y si el giro actual es menor o mayor a los umbrales definidos.

## 4.2 Experimentos
- Probe a añadir una parte integral pero no dio buenos resultados, al final la parte integral se sobreponia a los parametros P y D. Probe a reiniciarla cada vez que detectara una recta larga pero al final acabe descartando la idea. 

- Otra cosa que probe y no dio buenos resultados fue guardar la media de los ultimos giros, ultimas velocidades y ultimos centroides. La idea era utilizar esas medias para saber si estaba en recta o curva y ajustar los PD adecuadamente, pero el uso de medias retrasaba el tiempo de respuesta de mi sistema. 

- También probe la creación de una maquina de estados utilizando las medias y con el convex hull como vi a alguno de mis compañeros pero no me convencio el gasto computacional.

- Al final conclui que lo mejor era tener el mayor tiempo de respuesta posible por lo que descarte todas las medias y aumente bastante la parte de la derivada de la velocidad angular para poder girar bruscamente y ajustar la velocidad lineal acorde al giro.

- Tras algunas pruebas decidi que si en algún momento el coche pierde el centroide se pone la velocidad lineal a 0 y se mantiene la ultima direción de giro. Si no hay ultima direción de giro se gira hacia la derecha hasta encontrar la linea roja.

# 5. Tiempos
| Circuito     | Tiempo    |
|--------------|-----------|
| Nurburging   | 1 min 5 s |
| Simple       | 54 s      |
| Montreal     | 2 min 12 s|
| Montmelo     | 1 min 34 s|

# 6. Conclusiones
Me ha resultado interesante comprobar la relación entre utilizar más recursos para tomar una mejor decisión o tomar "peores" decisiones más rapido, cada vez que intentaba acumular más datos utilizando las medias de las ultimas iteraciones o implementando el convex hull notaba como tardaba más en reaccionar a los cambios bruscos en la pista.

# 7. Videos
#### 1. Simple
**Tiempo:** 54 segundos  
[![Simple](http://img.youtube.com/vi/l_i5rBDywQ8/0.jpg)](https://youtu.be/l_i5rBDywQ8 "Simple")

#### 2. Montmelo
**Tiempo:** 1 minuto 34 segundos  
[![Montmelo](http://img.youtube.com/vi/EcrBeE88NnQ/0.jpg)](https://youtu.be/EcrBeE88NnQ "Montmelo")

#### 3. Montreal
**Tiempo:** 2 minutos 12 segundos  
[![Montreal](http://img.youtube.com/vi/KrARgdzF3ck/0.jpg)](https://youtu.be/KrARgdzF3ck "Montreal")

#### 4. Nurburgring
**Tiempo:** 1 minuto 5 segundos  
[![Nurburgring](http://img.youtube.com/vi/35wVLdd8aHQ/0.jpg)](https://youtu.be/35wVLdd8aHQ "Nurburgring")


