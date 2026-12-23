# Inventario Ricopan Pastelería

App para el teléfono de las encargadas de la Pastelería Ricopan:

- **Hoy**: cada día pide contar 4 productos al azar y los cuadra con lo vendido en Fudo.
- **Contar**: conteo completo por área (Vitrina, Bodega Pastelería, Bodega Cocina, Bodega Servicio), con PDF.
- **Entradas**: producción, mermas, consumo interno y traspasos.
- **Facturas**: fotos de las facturas que llegan a la Pastelería, para cargarlas en Fudo.
- **Recetas**: fotos de las recetas con sus cantidades y rendimiento, para costear los productos terminados.
- **Cuadre**: diferencias entre lo contado y lo que debía haber.

Ingreso con usuario y clave de 4 números. Los datos se guardan en Firebase (proyecto de las apps de La Rusia, sección `ricopan_inventario`); las reglas de acceso están en `database.rules.ricopan.json`.
