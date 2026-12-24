# Computer Vision Lab

Experimentos en Google Colab para detectar objetos con YOLOv5, Faster R-CNN y DETR, y explorar qué regiones de una imagen influyen en las predicciones con Grad-CAM y LIME.

## ¿Por dónde empezar?

Para probar la detección con una imagen propia y sin entrenar un modelo, abre el notebook de DETR y selecciona el modelo preentrenado `facebook/detr-resnet-50`. Después puedes usar la misma imagen en el notebook de LIME para explorar una predicción.

| Notebook | Qué puedes hacer |
| --- | --- |
| [DETR](DETR_Inferencia_BBoxes_Colab.ipynb) | Cargar imágenes y visualizar los objetos detectados con recuadros. |
| [Faster R-CNN](FasterRCNN_Inferencia_BBoxes_Colab.ipynb) | Probar pesos preentrenados en COCO o cargar pesos propios en formato `.pth`. |
| [YOLOv5](YOLOv5_Tutorial.ipynb) | Entrenar, validar y realizar detecciones con YOLOv5. |
| [YOLOv5 con entrenamiento personalizado](Copia_de_YOLOv5_Tutorial.ipynb) | Configurar un conjunto de datos propio y reanudar el entrenamiento desde `last.pt`. |
| [Grad-CAM con YOLOv5](GradCAM_YOLOv5_Corregido.ipynb) | Generar mapas de calor para explorar las regiones que influyen en una predicción. |
| [LIME con DETR](LIME_DETR.ipynb) | Observar cómo cambia la predicción al ocultar segmentos de la imagen. |

## Ejecución en Google Colab

1. Descarga el archivo `.ipynb` desde la tabla y ábrelo en [Google Colab](https://colab.research.google.com/) desde **Archivo → Subir notebook**.
2. Si vas a entrenar, selecciona una GPU en **Entorno de ejecución → Cambiar tipo de entorno de ejecución**, según disponibilidad.
3. Ejecuta las celdas de instalación y configuración. Ajusta las rutas antes de cargar imágenes, datos o pesos.
4. Ejecuta las celdas del experimento elegido. Descarga los resultados que quieras conservar antes de cerrar la sesión.

## Archivos externos

El repositorio incluye los notebooks. Los conjuntos de datos y los pesos personalizados se proporcionan por separado.

- **YOLOv5**. Para reanudar el entrenamiento, revisa las rutas de `datajp.yaml` y `last.pt`. Las rutas de Google Drive dependen de tu cuenta.
- **Grad-CAM**. La celda que carga el modelo espera los pesos en `/content/best.pt`. Sube el archivo o modifica esa ruta.
- **LIME**. Para procesar varias imágenes, colócalas en `/content/images`. El notebook guarda los resultados en `/content/lime_outputs`. Si falta la biblioteca, ejecuta `%pip install lime` en una celda.
