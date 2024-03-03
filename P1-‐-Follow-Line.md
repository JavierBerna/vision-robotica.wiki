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
La entrada del PD de velocidad lineal es el valor absoluto de la velocidad angular, la cual utilizo como el error para calcular la parte P y D. Para ajustar la velocidad he definido 2 umbrales, uno para la aceleración maxima y otro para la alecelarión normal, utilizando estos umbrales y la ultima velocidad registrada he definido 5 estados: Aceleracion maxima, Frenado maximo, Frenado medio, Aceleracion media y Mantener velocidad. Se aplica un multiplicador distinto a la salida del PD tanto a la aceleración como al frenado dependiendo del estado, y el estado se decide según la ultima velocidad registrado y si el giro actual es menor o mayor a los umbrales definidos.

## 4.2 Experimentos con los PDs


# 5. Versiones

# 6. Tiempos
| Circuito     | Tiempo    |
|--------------|-----------|
| Nurburging   | 1 min 5 s |
| Simple       | 54 s      |
| Montreal     | 2 min 12 s|
| Montmelo     | 1 min 34 s|

# 7. Conclusiones

# 8. Videos
Simple: https://youtu.be/l_i5rBDywQ8
Montmelo: https://youtu.be/EcrBeE88NnQ
Montreal: https://youtu.be/KrARgdzF3ck
Nurburgring: https://youtu.be/35wVLdd8aHQ


