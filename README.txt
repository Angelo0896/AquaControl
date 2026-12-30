AquaControl v2 — Agua y Electricidad (Uso local en iPhone)
==========================================================

Novedades de esta versión:
1. Menú inicial con selector de servicio: Agua (Sedapal · m³) y Electricidad (Luz · kWh).
2. Lista única de inquilinos compartida desde la pantalla principal (no se repite por servicio).
3. Módulo de Electricidad independiente con la fórmula:
   (lectura actual - lectura anterior) × valor por kWh × 1.18
4. Almacenamiento reforzado para iPhone: IndexedDB + espejo en localStorage + migración automática desde v1.
5. Cierre de mes inteligente: avanza el periodo automáticamente, limpia la lectura actual, guarda el detalle exacto en el historial y permite deshacer el último cierre.
6. Alerta de consumos inusuales frente al promedio anterior y botón para enviar el cobro por WhatsApp / Compartir.
7. Respaldo unificado JSON con botón Compartir de iOS (ideal para guardar en Archivos / iCloud Drive).
8. Íconos para iPhone y Service Worker con limpieza automática de cachés viejas.

Cómo actualizar en GitHub:
1. Sube todos los archivos de esta carpeta a la raíz de tu repositorio Angelo0896/AquaControl:
   - index.html
   - manifest.json
   - sw.js
   - icon-192.png
   - icon-512.png
   - apple-touch-icon.png
   - README.txt
2. En tu iPhone, si ya la tenías instalada, ciérrala por completo y ábrela con conexión a internet para que cargue la v2.
3. Si ya tenías datos guardados en la v1, se migran automáticamente a la nueva estructura.
