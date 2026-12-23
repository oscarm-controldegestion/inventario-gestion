# Inventario Diario

App para el teléfono de las encargadas de cada local. Cada usuario está asociado a un local y solo ve los datos de ese local.

- **Hoy**: cada día pide contar 4 productos al azar y los cuadra con lo vendido en Fudo.
- **Contar**: conteo completo por área, con PDF.
- **Entradas**: producción, mermas, consumo interno y traspasos.
- **Facturas**: solo la foto; proveedor, folio, productos y montos se leen solos.
- **Recetas**: solo la foto; ingredientes y costo por unidad se calculan solos.
- **Cuadre**: diferencias entre lo contado y lo que debía haber.

Ingreso con usuario y clave de 4 números. Los datos quedan en Firebase (proyecto de las apps de La Rusia), sección `inventario_diario`, separados por local. Reglas de acceso: `database.rules.json`.
