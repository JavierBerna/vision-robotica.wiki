# Autolocalización 3D

## Introducción
El proyecto tiene como objetivo realizar la calibración de una cámara y la detección de marcadores Aruco para la autolocalización de la cámara en un entorno 3D. La calibración se lleva a cabo mediante el tablero de "ajedrez" proporcionado por opencv. Y posteriormente, se realiza la detección de tags Aruco para determinar la posición y orientación de la cámara.

El resultado obtenido muestra la orientación y el desplazamiento de la cámara continuamente, mediante la detección de dichos marcadores. Para lograr esto, se determinó la posición de la cámara en el espacio utilizando la técnica de Perspective-n-Point, identificando un marcador específico.

Pasos a seguir:
1. Calibración de la cámara
2. Generación y detección de los Tags
3. Autolocalización de la cámara
4. Representación 3D

## Calibración de la Cámara
![Picture 2024-05-04 17-55-40](https://github.com/JavierBerna/vision-robotica/assets/10074581/b7196619-ce80-4992-b49a-e184a2fbdeee)

Para calibrar la cámara, se emplean 15 imagenes tomadas con la webcam de un portatil. Se utiliza la biblioteca OpenCV para detectar las esquinas del tablero y calcular los parámetros intrínsecos, como la matriz de la cámara (K) y los coeficientes de distorsión. Estos parámetros se almacenan para usarlos en correcciones futuras. Los pasos incluyen:
- Cargar las imágenes de calibración.
- Detectar las esquinas del tablero de ajedrez en cada imagen.
- Refinar las esquinas detectadas.
- Calcular la matriz de la cámara y coeficientes de distorsión utilizando el método de `calibrateCamera` de OpenCV.
- Guardar los parámetros obtenidos.

## Detección de los Tags
![4x4_1000-39](https://github.com/JavierBerna/vision-robotica/assets/10074581/45577c6e-5c4c-49a3-8e58-0e7be46c70f9)

Los marcadores Aruco, una variante de códigos QR, se utilizan para proporcionar puntos de referencia. Se identifican en tiempo real mediante opencv, los pasos a seguir son:
- Se crea un diccionario Aruco con el patrón y tamaño esperado del tag.
- A través de la cámara calibrada, se detectan las esquinas del tag y se determinan su identificador único.
- Se calcula la posición relativa de cada tag.

## Autolocalización de la Cámara
Utilizando la función `cv2.solvePnP` y la detección del marcador, se determina la posición y orientación de la cámara en el espacio 3D:
- Se calcula la pose (rotación y traslación) del marcador.
- La información de la pose de los tags se traduce en la ubicación y orientación de la cámara en el espacio.
- La orientación se representa visualmente mediante una pirámide 3D, mientras que la trayectoria de la cámara se registra para mostrar un rastro de movimiento.

## Representación 3D
![Example](https://github.com/JavierBerna/vision-robotica/assets/10074581/c8a8caa0-3a49-4196-8850-712157f12984)


## Conclusiones
Añado un video con los resultados finales del programa.
[P3](https://www.youtube.com/watch?v=iVzvgVNXprA&ab_channel=JavierBerna)

