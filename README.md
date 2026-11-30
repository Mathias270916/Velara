# VELARA — tienda estática

## Archivos para publicar

Sube el contenido de esta carpeta a un repositorio de GitHub. Para Vercel, importa ese repositorio y deja como directorio de salida la raíz: no requiere instalación ni compilación.

- `index.html`: tienda pública.
- `admin.html`: panel de control de productos.
- `catalog-data.js`: catálogo publicado.
- `logo-velara.png`: logo de la marca.

## Actualizar productos

1. Abre `admin.html` desde la misma URL donde se publicó la tienda.
2. Agrega, edita o elimina productos y pulsa **Guardar producto**.
3. Usa **Descargar catalog-data.js**.
4. Reemplaza `catalog-data.js` en GitHub por el archivo descargado y vuelve a desplegar en Vercel.

El panel también actualiza la vista de esa computadora de inmediato. Descargar y publicar `catalog-data.js` permite que el cambio llegue a todos los visitantes.

## Dirección privada del panel

Después de publicar en Vercel, abre el panel en `https://TU-DOMINIO.vercel.app/velara-control`. Esa ruta no aparece enlazada en la tienda pública.

> Importante: una web estática no puede guardar productos para todos los visitantes por sí sola. Para que el panel actualice el catálogo global al instante se necesita conectar una base de datos y autenticación (por ejemplo, Supabase).

## Pedidos

El checkout recopila cédula, método de pago, modalidad de entrega, teléfono, dirección (para delivery) y nota. Al confirmar, abre WhatsApp de VELARA con el pedido ya redactado. No procesa pagos dentro del sitio.
