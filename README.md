# Game4Good · Torneos solidarios

Sitio estático que presenta la iniciativa Game4Good, una plataforma ficticia para organizar torneos y campañas gamers con fines solidarios. Incluye la landing pública, una página para potenciales aliados y un pequeño panel de administración orientado a demostrar cómo podrían gestionarse los eventos.

## Contenido principal

- `index.html`: landing page con hero, métricas, próximos torneos, ranking solidario, testimonios y galería.
- `quierocolaborar.html`: formulario y argumentos para empresas, fundaciones o streamers que quieran sumarse como aliados.
- `admin.html`: panel de ejemplo con login básico, formulario de alta/modificación y tabla dinámica de torneos (`Editar`/`Quitar`). Por ahora opera sobre un array local, pero la UI ya referencia el flujo deseado con `data/torneos.json`.
- `assets/`: imágenes usadas en la galería.
- `docs/reglamento-general.pdf`: ejemplo de documentación descargable para los torneos.

## Tecnologías

- HTML5 + CSS personalizados sobre Bootstrap 5.3 (CDN).
- JavaScript plano para interacciones ligeras (login de ejemplo en `index.html` y CRUD simulado en `admin.html`).
- No requiere build ni dependencias externas más allá del CDN de Bootstrap.

## Cómo ejecutar

1. Cloná o copiá la carpeta del proyecto.
2. Abrí `index.html` directamente en tu navegador **o** levantá un servidor estático (recomendado para evitar problemas con rutas relativas), por ejemplo:

   ```bash
   # En la carpeta del proyecto
   python -m http.server 5500
   ```

3. Visitá `http://localhost:5500/index.html`.
4. Navegá al panel administrativo con `http://localhost:5500/admin.html`.

## Panel administrativo

- El login de demostración se completa desde la landing (`usuario: mari`, `contraseña: 123`) y redirige a `admin.html?user=mari`.
- En el panel podés crear, editar o quitar torneos; se renderizan en la tabla junto al contador de activos.
- Las acciones todavía no persisten en disco: los datos se guardan en memoria mientras dure la sesión del navegador. El archivo `data/torneos.json` está reservado para una futura API (mencionada en el texto del panel).

## Próximos pasos sugeridos

- Conectar el formulario del panel con un backend real (por ejemplo, la API en Flask mencionada en los textos) que maneje `data/torneos.json`.
- Internacionalizar las páginas o agregar más secciones de contenido dinámico.
- Añadir pruebas automatizadas/linting si se escala el JavaScript.
