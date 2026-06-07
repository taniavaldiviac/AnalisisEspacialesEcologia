# Introducción al análisis espacial en ecología

Página web del curso **Introducción al análisis espacial en ecología** (Maestría en Ciencias en el Uso, Manejo y Preservación de los Recursos Naturales — CIBNOR, clave 9446).

- **Curso / temario:** Dr. Pedro Peña Garcillán
- **Ejercicios prácticos y página web:** Dra. Tania Valdivia Carrillo

La página se construye con **Quarto Website** y se publica con **GitHub Pages** desde la rama `gh-pages` (automatizado vía GitHub Actions).

## Estructura

```
.
├── _quarto.yml                      # Configuración del sitio
├── styles.scss                      # Tema verde / tierra
├── index.qmd                        # Portada
├── syllabus.qmd                     # Datos generales, evaluación
├── programa.qmd                     # Programa detallado por unidad
├── referencias.qmd                  # Lecturas recomendadas
├── 01-introduccion.qmd              # Unidad I  (placeholder teórico)
├── 02-marcos-conceptuales.qmd       # Unidad II (placeholder teórico)
├── 03-estructura-espacial.qmd       # Unidad III (placeholder teórico)
├── 04-patrones-puntos.qmd           # Unidad IV  — texto principal
├── 04-1-cluster-thomas.qmd          # Unidad IV  — práctica
├── 04-2-patrones-dos-variables.qmd  # Unidad IV  — práctica
├── 05-estructura-funciones.qmd      # Unidad V   — texto principal
├── 05-1-autocorrelacion.qmd         # Unidad V   — práctica (Moran/Geary)
├── 05-2-variograma.qmd              # Unidad V   — práctica (variograma)
├── 05-3-mantel.qmd                  # Unidad V   — práctica (Mantel)
├── 06-interpolacion.qmd             # Unidad VI  (placeholder teórico)
├── 07-particion-espacio.qmd         # Unidad VII (placeholder teórico)
├── ejercicio-final.qmd              # Ejercicio final
├── images/                          # Imágenes
└── .github/workflows/publish.yml    # GitHub Action de publicación
```

## Desarrollo local

```bash
# Render completo
quarto render

# Previsualización con servidor local (auto-reload)
quarto preview
```

El sitio renderizado queda en `docs/` (ignorado por defecto en `.gitignore` excepto para la publicación).

## Publicación

Cada `push` a `main` dispara el workflow `Quarto Publish` que:

1. Instala Quarto y R con los paquetes necesarios.
2. Ejecuta `quarto render`.
3. Publica el contenido de `docs/` en la rama `gh-pages`.

Para habilitar la página en GitHub:

1. Ve a *Settings → Pages*.
2. En *Source* selecciona la rama `gh-pages` y la carpeta `/ (root)`.
3. Guarda. La página estará disponible en `https://taniavaldiviac.github.io/AnalisisEspacialesEcologia/`.

## Software requerido

- [Quarto](https://quarto.org) ≥ 1.4
- R ≥ 4.2 con los paquetes: `spatstat`, `spatstat.geom`, `spatstat.explore`, `spatstat.random`, `gstat`, `spdep`, `sf`, `vegan`, `ggplot2`, `viridis`.

## Licencia

© Dr. Pedro Peña Garcillán (curso) · Dra. Tania Valdivia Carrillo (ejercicios y página) — Todos los derechos reservados.
