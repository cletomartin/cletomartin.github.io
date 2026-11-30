# cleto.es

Web personal en español (`/`) e inglés (`/en/`). HTML y CSS estáticos, sin
JavaScript ni dependencias externas: no hay nada que compilar.

| Fichero          | Qué es |
|------------------|--------|
| `index.html`     | Versión en español |
| `en/index.html`  | Versión en inglés; hay que mantenerla a la par que la española |
| `style.css`      | Estilos comunes, con modo oscuro automático |
| `favicon.svg`    | Icono (prompt de terminal) |
| `404.html`       | Página de error |
| `CNAME`          | Dominio para GitHub Pages |

Para verla en local:

    python3 -m http.server -d . 8000

Para publicarla en GitHub Pages: subir el repo, activar Pages sobre la rama
`main` y apuntar el DNS de `cleto.es` a GitHub (registros A a
185.199.108.153–185.199.111.153, o ALIAS/ANAME a `cletomartin.github.io`).
