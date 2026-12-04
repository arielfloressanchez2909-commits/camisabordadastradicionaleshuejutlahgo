# Bordados de Huejutla — versión estática para GitHub Pages

Esta carpeta es una **conversión frontend de demostración** del ZIP original. Está preparada para GitHub Pages y no requiere PHP, MySQL, XAMPP ni backend.

## Publicación
1. Crea un repositorio público en GitHub.
2. Sube el contenido de esta carpeta (el archivo `index.html` debe quedar en la raíz del repositorio).
3. En GitHub abre **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**, selecciona `main` y `/ (root)`, y guarda.
5. Espera la URL publicada. Reemplaza `TU-USUARIO` y `TU-REPOSITORIO` en las etiquetas canonical, `robots.txt` y `sitemap.xml`.

## Configurar Google Search Console
1. Añade la URL pública de GitHub Pages como propiedad.
2. Verifica mediante el método que Google indique (por ejemplo, etiqueta HTML o archivo HTML). La verificación no se ha inventado ni completado.
3. Sustituye la URL de ejemplo del sitemap por la dirección real y envía `sitemap.xml`.

## Configurar Google Analytics 4
1. Crea una propiedad GA4 y copia tu ID real `G-XXXXXXXXXX`.
2. En cada HTML, sustituye `window.BH_GA_ID=''` por el ID real, por ejemplo `window.BH_GA_ID='G-XXXXXXXXXX'`.
3. La carga de GA queda condicionada al botón **Aceptar analítica**. Revisa los requisitos de consentimiento y privacidad aplicables antes de publicar.

## Funciones de demostración
- Catálogo, filtro de búsqueda y fichas de producto a partir de las imágenes y nombres disponibles.
- Carrito con cantidades y eliminación, almacenado en `localStorage`.
- Formulario de contacto con validación y guardado local; no envía correos.
- Registro/inicio de sesión de demostración, sin autenticación segura.
- Panel local de demostración y exportación de mensajes.

## Limitaciones importantes
- El ZIP proporcionado no contiene un volcado SQL ni datos de la base de datos. Por ello no se pudieron recuperar nombres de categorías de la base, precios, descripciones completas, tallas/stock ni publicaciones del blog. Los precios se muestran como “por consultar”; no se inventaron.
- Las operaciones de compra/pago, pedidos, inventario, cuentas y administración no son transacciones reales. No se cobran tarjetas ni se procesan pedidos.
- La configuración original contiene valores de ejemplo para WhatsApp y redes sociales; comprueba y sustituye esos datos antes de publicar.
- La página de video no se incluyó porque el ZIP no contiene `assets/video/proceso-bordado.mp4`; se conserva el póster original.
- El diseño utiliza la hoja CSS original y los recursos gráficos originales. Se añadieron páginas estáticas donde el backend no podía ejecutarse en GitHub Pages.

## Informe de migración
- Archivos PHP de páginas encontrados: 31 (incluyendo páginas de administración y flujos de pago).
- Componentes PHP en `includes/`: 12 (configuración, sesión, base de datos, carrito, pedidos, pagos, correo, blog, tickets, cabecera, pie y tarjeta).
- Las páginas públicas principales fueron reconstruidas como HTML estático; los flujos dependientes de backend se simularon o se explicaron como limitaciones.
- No se modificó el ZIP original. Esta carpeta es una copia de trabajo independiente.
