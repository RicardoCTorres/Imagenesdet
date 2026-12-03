# Clasificador Inteligente de Imágenes con TensorFlow.js y MobileNet

Aplicación web desarrollada como proyecto académico para el despliegue de soluciones inteligentes en el cliente web. Utiliza visión computacional acelerada por WebGL para identificar objetos mediante subida de archivos o video en tiempo real.

## Características Técnicas
* **Motor de Inferencia:** TensorFlow.js (`@tensorflow/tfjs`) con modelo MobileNet v2.
* **Procesamiento Local:** Ejecución completa en el navegador sin transmisión de imágenes a servidores remotos.
* **Mecanismo de Optimización:** Pre-procesamiento mediante escalado en Canvas auxiliar a $224 \times 224$ píxeles, reduciendo los tiempos de cálculo en más de un 70%.
* **Despliegue Continuo:** Publicado vía GitHub Pages con protocolo seguro HTTPS.

## Requisitos de Ejecución
* Navegador moderno compatible con WebGL y ECMAScript 6 (Google Chrome, Firefox, Microsoft Edge o Safari).
* Conexión a internet para la carga inicial de los pesos del modelo vía CDN.
* Permisos de hardware para la cámara web (únicamente en el modo en vivo).

## enlace de ejecucion del programa
URL: https://ricardoctorres.github.io/Imagenesdet/
