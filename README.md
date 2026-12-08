# yiorchmansite

Sitio web personal de Manfred Montero, estático (HTML + CSS, sin instalar nada), publicado con GitHub Pages:
https://manfredmontero.github.io/yiorchmansite/

## Idiomas

- **Inglés (principal)** en la raíz: `index.html`, `consulting.html`, `nutriqa.html`.
- **Español** en `es/`: `es/index.html`, `es/asesorias.html`, `es/nutriqa.html`.
- `styles.css` es compartido por ambos.

Cada página tiene un botón "Español" / "English" que lleva a la misma página en el otro idioma.
Al cambiar un texto, cámbialo en las dos versiones.

## Agregar un proyecto nuevo

1. Copia `nutriqa.html` (inglés) y `es/nutriqa.html` (español) con el nombre del nuevo proyecto y cambia su contenido.
2. En cada página nueva, ajusta el enlace del botón de idioma y los `<link rel="alternate">` para que apunten a su pareja.
3. Agrega el enlace al menú de **todas** las páginas, en los dos idiomas.
4. En `index.html` y `es/index.html`, sección de proyectos, copia una tarjeta `<a class="card project">` y apúntala a la nueva página.
