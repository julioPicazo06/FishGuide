# Producto
Guía de peces ornamentales de agua dulce, en español, con catálogo y reconocimiento de fotografías offline en iOS. No se requiere tener peces: pruebas con imágenes autorizadas almacenadas en galería o fixtures independientes.
## Alcance
PoC: clasificador general preentrenado en iPhone, luego 10 especies candidatas. MVP: catálogo objetivo de 100 especies, no necesariamente reconocibles todas; selección de foto, top-3, rechazo de desconocidos, fichas y favoritos. Sin cámara, vídeo, YOLO, SAM, backend, login, nube, Android o monetización por ahora.
## Objetivos experimentales, no resultados
Macro F1 >= 0.85, top-3 >= 0.95, modelo <20 MB, inferencia <500 ms en iPhone 14; revisar después del baseline. Reportar también latencia extremo a extremo y errores. Offline obligatorio con fotos realmente locales. Una confianza alta no garantiza identificación correcta.
Las fichas incluirán taxonomía, nombres, fotos acreditadas, temperatura, pH, tamaño, alimentación y cuidados con fuentes verificadas; no publicar datos biológicos sin revisión.
