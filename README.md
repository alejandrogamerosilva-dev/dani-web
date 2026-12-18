# Dani y el Elixir del Sabor

Videojuego web en pixel art. Todo el juego vive en un solo archivo: `index.html` (sin dependencias ni paso de compilación).

## Publicar en Cloudflare Pages

1. Sube el contenido de esta carpeta a un repositorio de GitHub (puede ser privado).
2. En Cloudflare: Workers & Pages > Create > Pages > Connect to Git, y elige el repositorio.
3. Configuración de build:
   - Framework preset: `None`
   - Build command: (vacío)
   - Build output directory: `/`
4. Guarda y despliega. Luego, en el proyecto: Custom domains > Set up a custom domain.

## Actualizar el juego

Reemplaza `index.html` por la versión nueva y haz commit; Cloudflare vuelve a desplegar solo.

## Jugar en iPad

Abre el dominio en Safari, gira el iPad en horizontal y, para pantalla completa, usa Compartir > Agregar a pantalla de inicio.
