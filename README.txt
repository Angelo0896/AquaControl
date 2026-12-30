# AquaControl – primera versión

Aplicación web instalable (PWA) para iPhone, con almacenamiento local en el navegador.

## Incluye
- Alta, edición y eliminación de inquilinos.
- Lecturas anterior y actual por medidor.
- Consumo residual asignado al primer piso.
- Distribución proporcional del importe total del recibo.
- Cierre mensual: las lecturas actuales pasan a ser las anteriores del siguiente mes.
- Historial y exportación/restauración de copia JSON.
- Caché para abrir sin conexión después de la primera carga.

## Instalación en iPhone
Esta carpeta debe publicarse primero en un alojamiento HTTPS estático (por ejemplo GitHub Pages). Después:
1. Abre la dirección HTTPS en Safari.
2. Pulsa Compartir.
3. Elige “Añadir a pantalla de inicio”.
4. Abre AquaControl desde su icono.

## Importante
Los datos se guardan localmente en el almacenamiento del navegador de ese iPhone. No se envían a un servidor. Si borras los datos de Safari, cambias de navegador o de dispositivo, puedes perderlos: exporta copias periódicas desde Pagos > Exportar copia.
