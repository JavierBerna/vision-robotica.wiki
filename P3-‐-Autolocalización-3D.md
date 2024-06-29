## Introducción
El proyecto tiene como objetivo realizar la calibración de una cámara y la detección de marcadores Aruco para la autolocalización de una cámara en un entorno 3D. La calibración se lleva a cabo mediante el tablero de "ajedrez" proporcionado por opencv. Y posteriormente, se realiza la detección de tags Aruco para determinar la posición y orientación de la cámara.

El resultado obtenido muestra la orientación y el desplazamiento de la cámara continuamente. Para lograr esto se determinó la posición de la cámara en el espacio utilizando la técnica de Perspective-n-Point, identificando un marcador específico.

Pasos a seguir:
1. Calibración de la cámara
2. Generación y detección de los Tags
3. Autolocalización de la cámara
4. Representación 3D

## Calibración de la Cámara
<img src="https://github.com/JavierBerna/vision-robotica/assets/10074581/bfa3a479-2b71-49c3-9bf9-cd4ca6c17ed6" width="800">

Para calibrar la cámara, se emplean 26 imagenes tomadas con la webcam de un portatil. Se utiliza la biblioteca OpenCV para detectar las esquinas del tablero y calcular los parámetros intrínsecos, como la matriz de la cámara (K) y los coeficientes de distorsión. Estos parámetros se guardan en un fichero y se cargan cuando se va a realizar la detección. Los pasos para la calibración son:
- Cargar las imágenes de calibración.
- Detectar las esquinas del tablero de ajedrez en cada imagen.
- Refinar las esquinas detectadas.
- Calcular la matriz de la cámara y coeficientes de distorsión utilizando el método de `calibrateCamera` de OpenCV.
- Guardar los parámetros obtenidos.

## Detección de los Tags
![4x4_1000-39](https://github.com/JavierBerna/vision-robotica/assets/10074581/45577c6e-5c4c-49a3-8e58-0e7be46c70f9)

Los marcadores Aruco, una variante de códigos QR, se utilizan para proporcionar puntos de referencia. Se identifican en tiempo real mediante opencv, los pasos a seguir son:
- Se crea un diccionario Aruco con el patrón y tamaño esperado del tag. Por ejemplo utilizando esta web: https://chev.me/arucogen/
- Utilizando la cámara calibrada, se detectan las esquinas del tag y se determinan su identificador único con el metodo: `cv2.aruco.detectMarkers`

## Autolocalización de la Cámara
Utilizando la función `cv2.solvePnP` y la detección del marcador, se determina la posición y orientación de la cámara en el espacio 3D:
- Se calcula la pose (rotación y traslación) de la cámara en relación con el marcador.
- La orientación se representa visualmente mediante una pirámide 3D, mientras que la trayectoria de la cámara se registra para mostrar un rastro de movimiento.
- El centro optico óptico se calcula utilizando `cv2.Rodrigues` y `-R.T @ tvec`

## Representación 3D
Para mostrar los resultados, se representan en un espacio 3D el marcador y la cámara. La cámara tiene un rastro verde que indica sus ultimas 70 posiciones, y se dibuja una piramide inversa con la cima en el foco de la camara y orientada hacia el marcador aruco.

![Example](https://github.com/JavierBerna/vision-robotica/assets/10074581/c8a8caa0-3a49-4196-8850-712157f12984)
![Screenshot from 2024-06-29 00-20-01](https://github.com/JavierBerna/vision-robotica/assets/10074581/8f673221-d72f-417c-be06-65ade4fcd2e2)

## Resultados y Conclusiones
La calibración y detección no me han resultado complejas, la mayor dificultad ha sido la representación 3D de la cámara y la baliza. Para la baliza decidi utilizar los marcadores Aruco debido a la integración existente en la biblioteca OpenCV, y su uso fue muy sencillo.

Aunque el sistema de autolocalización funciono efectivamente en tiempo real, se nota cierto "nerviosismo" debido a que no se suaviza la posición actual de la cámara utilizando las posiciones anteriores, esto podria ser una mejora a futuro.

Añado un video con los resultados finales del programa:
[P3 | Autolocalización 3D](https://youtu.be/40LjzvYanok)