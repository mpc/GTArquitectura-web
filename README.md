# GTArquitectura Web

Este es un sitio web estático para GTArquitectura, diseñado con HTML, CSS (Tailwind) y imágenes.

## Despliegue en Cloudflare Pages

Para desplegar este proyecto en Cloudflare Pages:

1. Asegúrate de que el repositorio esté en GitHub (ya está configurado como `GTArquitectura-web` en la cuenta `mpc`).

2. Ve a [Cloudflare Dashboard](https://dash.cloudflare.com/) y selecciona "Pages".

3. Conecta tu repositorio GitHub:
   - Elige "Create a project" > "Connect to Git".
   - Selecciona el repositorio `mpc/GTArquitectura-web`.
   - Rama: `main`.

4. Configuración del build:
   - **Build command**: Deja vacío (no es necesario para HTML puro).
   - **Build output directory**: `.` (raíz del proyecto).
   - **Root directory**: `/` (opcional, por defecto).

5. Haz clic en "Save and Deploy".

El sitio se desplegará automáticamente y obtendrás una URL como `https://gtarquitectura-web.pages.dev`.

## Estructura del proyecto

- `index.html`: Página principal.
- `images/`: Carpeta con imágenes (logo.jpg, fondo.jpg).

## Notas

- Las rutas de imágenes son relativas (`./images/`), compatibles con Cloudflare Pages.
- El sitio usa Tailwind CSS desde CDN, por lo que no requiere build adicional.