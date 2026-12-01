# cleto.es

Web personal en inglés (`/`, por defecto) y español (`/es/`). HTML y CSS
estáticos, sin dependencias externas: no hay nada que compilar. Un pequeño
script lleva a `/es/` a quien tenga el navegador en español, salvo que haya
elegido idioma con el selector (se guarda en `localStorage`), y otro calcula
el `uptime` de la terminal de la portada.

| Fichero          | Qué es |
|------------------|--------|
| `index.html`     | Versión en inglés (por defecto) |
| `es/index.html`  | Versión en español; hay que mantenerla a la par que la inglesa |
| `en/index.html`  | Redirección a `/` para los enlaces antiguos |
| `style.css`      | Estilos comunes, tema oscuro |
| `favicon.svg`    | Icono (prompt de terminal) |
| `404.html`       | Página de error |
| `cleto.asc`      | Clave GPG pública (solo con la identidad de cleto@cleto.es) |
| `.well-known/`   | `security.txt` y el directorio de claves WKD (`gpg --locate-keys cleto@cleto.es`) |
| `CNAME`          | Dominio para GitHub Pages |

Para verla en local:

    python3 -m http.server -d . 8000

Para publicarla en GitHub Pages: subir el repo, activar Pages sobre la rama
`main` y apuntar el DNS de `cleto.es` a GitHub (registros A a
185.199.108.153–185.199.111.153, o ALIAS/ANAME a `cletomartin.github.io`).

Si cambia la clave GPG, hay que regenerar `cleto.asc` y el fichero de
`.well-known/openpgpkey/hu/`:

    gpg --armor --export-options export-minimal \
        --export-filter 'keep-uid=mbox = cleto@cleto.es' \
        --export 1FC9AF77380C91A8545F4CE24933DAB400EF5DFB > cleto.asc
    gpg --export-options export-minimal \
        --export-filter 'keep-uid=mbox = cleto@cleto.es' \
        --export 1FC9AF77380C91A8545F4CE24933DAB400EF5DFB \
        > .well-known/openpgpkey/hu/8itsawde7gwyt1tobazbrr5kboc8ojgt

`security.txt` caduca el 1 de diciembre de 2027: hay que renovar la fecha.
