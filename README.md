# QR Studio
Generador estático sin servidor ni dependencias remotas. Subir todos los archivos a la raíz de un repositorio GitHub. En Settings > Pages > Build and deployment seleccionar Deploy from a branch, main y /(root). Abrir la dirección que GitHub indique. No requiere PHP.

## Prueba local
Ejecutar `python -m http.server 8000` en esta carpeta y abrir `http://localhost:8000`. También se puede abrir index.html directamente para generar QR, pero la instalación PWA, cámara y portapapeles requieren un contexto seguro (HTTPS o localhost). La PWA funciona sin conexión tras la primera carga exitosa y la instalación del service worker. En iOS se puede añadir a inicio mediante Safari si el sistema lo admite.

## Funciones y límites
Texto, URL, WiFi, vCard 3.0; niveles L/M/Q/H; PNG, JPEG y SVG; colores, tamaño, margen, logotipo, transparencia y modo oscuro. La lectura depende de BarcodeDetector y no está disponible en todos los navegadores. El logotipo puede reducir la legibilidad incluso con nivel H. JPEG no admite transparencia. El contenido no se almacena ni se envía a terceros. Solo se guarda la preferencia de tema. Se utiliza CSS propio y una copia local de QRCode for JavaScript (MIT), sin CDN. Al modificar archivos incrementar CACHE en sw.js para actualizar la PWA.
