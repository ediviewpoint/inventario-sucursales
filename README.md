# Inventario por sucursales

**Conteo físico de productos desde el teléfono o una lectora de códigos, organizado por sucursal y zona.**

PWA pensada para el trabajo en almacén: registra el conteo, conserva los datos en el dispositivo y genera un Excel para cargarlo como Ingreso de Productos en Gemgloo.

## Qué resuelve

- Organizar una sesión de conteo por sucursal, almacén y zona.
- Registrar productos y números de serie mediante lectora, cámara o ingreso manual.
- Usar OCR como ayuda para leer etiquetas.
- Conservar registros localmente y continuar el conteo sin conexión después de cargar la aplicación y los recursos necesarios.
- Exportar el resultado para su revisión e importación en el ERP.

## Tecnología

| Parte | Implementación |
| --- | --- |
| Interfaz | HTML, CSS y JavaScript |
| Persistencia | IndexedDB, con respaldo de compatibilidad en localStorage |
| Aplicación instalable | Manifest y service worker |
| Lectura de códigos | BarcodeDetector y ZXing |
| Lectura de etiquetas | Tesseract.js |

## Probar en local

Clona el repositorio y sirve esta carpeta con un servidor estático. Por ejemplo, si tienes Python instalado:

```bash
git clone https://github.com/ediviewpoint/inventario-sucursales.git
cd inventario-sucursales
python -m http.server 8080
```

Abre <http://localhost:8080>. Para usar la cámara desde un teléfono, publica la aplicación en un origen HTTPS y concede el permiso cuando lo solicite el navegador. La disponibilidad de cámara, OCR y lectura de códigos depende del dispositivo.

## Flujo de uso

1. Crea o selecciona la sesión y la sucursal.
2. Define las zonas del conteo y carga el catálogo si lo necesitas.
3. Escanea o registra los productos y sus series.
4. Revisa cantidades y costos.
5. Exporta el Excel y comprueba los datos antes de importarlos al ERP.

## Datos y alcance

Los inventarios se almacenan en el navegador del dispositivo. No hay sincronización central entre teléfonos; exporta un respaldo antes de limpiar los datos del navegador o cambiar de equipo. Este repositorio contiene el código de la aplicación.

## Estructura

- `index.html`: interfaz, lógica de conteo y exportación.
- `manifest.json` y `sw.js`: instalación y caché de la PWA.
- `bd.min.js`, `zxing.min.js` y `zxing_reader.wasm`: lectura de códigos.
- `tesseract.min.js` y `worker.min.js`: soporte OCR.

## Librerías incluidas

- barcode-detector / zxing-wasm — MIT.
- tesseract.js — Apache-2.0.
- @zxing/library — Apache-2.0.
