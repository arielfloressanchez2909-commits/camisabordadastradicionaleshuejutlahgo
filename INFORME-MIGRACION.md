# Informe de migración

## Archivos PHP encontrados en el ZIP original

- `entrada.php`
- `logout.php`
- `carrito.php`
- `salud.php`
- `admin/productos.php`
- `admin/_inicio.php`
- `admin/index.php`
- `admin/blog.php`
- `admin/tickets.php`
- `admin/pedidos.php`
- `admin/mensajes.php`
- `sitemap.php`
- `checkout.php`
- `catalogo.php`
- `index.php`
- `pedido.php`
- `pago-resultado.php`
- `soporte.php`
- `404.php`
- `notificacion.php`
- `registro.php`
- `contacto.php`
- `robots.php`
- `historia.php`
- `includes/sesion.php`
- `includes/pagos.php`
- `includes/footer.php`
- `includes/db.php`
- `includes/carrito_fn.php`
- `includes/correo.php`
- `includes/blog.php`
- `includes/config.php`
- `includes/tickets.php`
- `includes/pedidos.php`
- `includes/tarjeta.php`
- `includes/header.php`
- `mis-compras.php`
- `pagar.php`
- `producto.php`
- `blog.php`
- `login.php`
- `pago-demo.php`
- `servicios.php`

## Qué se hizo

- Se conservaron sin modificación los archivos de `assets/img/` y `assets/css/style.css`.
- Se creó navegación HTML estática y páginas HTML para inicio, catálogo, detalle, carrito, contacto, historia, blog, servicios, soporte, ingreso, registro, administración de demostración y error 404.
- Se reemplazó la lógica del carrito, filtros, formulario, perfil de demostración y panel local por JavaScript y `localStorage`.
- Se prepararon `robots.txt`, `sitemap.xml`, metadatos SEO, canonical de ejemplo y configuración GA4 condicionada a consentimiento.

## Funciones del backend no reproducibles en GitHub Pages

- Base de datos MySQL, autenticación segura, sesiones PHP, CSRF, roles, inventario real, gestión persistente de pedidos, notificaciones y correo.
- Procesamiento de pagos y conexión a Mercado Pago.
- CRUD administrativo multiusuario, tickets y gestión de mensajes en servidor.
- Contenido real del catálogo y blog dependiente de MySQL: el ZIP no incluyó el volcado SQL.

## Advertencias

- Los productos se identifican a partir de los nombres de imágenes presentes. Los precios no estaban disponibles, así que se indica “Precio por consultar”.
- Las funciones locales no son seguras para producción y solo persisten en el navegador de cada visitante.
- El ZIP original permanece intacto.
