# Levantamiento de inventario

App web instalable (PWA) para contar inventario físico por zonas con pistola lectora o cámara, sin internet, y exportar un Excel listo para cargar como Ingreso de Productos en Gemgloo.

Todo se guarda solo en el teléfono (IndexedDB). Este repositorio contiene solo el código.

## Librerías incluidas
- barcode-detector / zxing-wasm (MIT): lector de códigos.
- tesseract.js (Apache-2.0): lectura de texto de etiquetas.
- @zxing/library (Apache-2.0): lector de respaldo.
