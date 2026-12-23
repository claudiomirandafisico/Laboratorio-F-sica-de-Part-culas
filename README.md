# Laboratorio de Física de Partículas y Cuántica (v3)

Aplicación web estática (un solo `index.html`, sin compilación) con **portada minimalista**, **barra superior compacta de una sola línea** para aprovechar toda la pantalla en celular y PC, **estética negra OLED** con acentos sobrios en ámbar, blanco tiza, verde fósforo y bermellón, y soporte **PWA instalable** en Chrome (Windows y Android).

## Novedades de la v3

- **Portada dedicada**: pantalla inicial limpia con el título *Laboratorio de Física de Partículas y Cuántica*, avance (`X/6`), botón **Entrar al laboratorio**, botón **Instalar aplicación** y acceso rápido a cada tema.
- **Máximo espacio de interacción**: dentro de los módulos desaparece el encabezado grande; arriba queda solo una barra delgada con botón de inicio (`⌂`) y la lista horizontal de temas.
- **Paleta negra de laboratorio (`#000000`)**: superficies en negro/grafito (`#0a0a0a`, `#111111`, `#171717`) y acentos instrumentales (ámbar `#e6a23c`, bermellón `#e05a47`, verde fósforo `#6abf7b`, blanco tiza `#f3f2ee`).
- **Instalación real en Chrome (PWA)**: `manifest.json` con iconos `any` y `maskable` separados + `sw.js` con estrategia *network-first* para HTML + captura de `beforeinstallprompt`.

## Por qué Chrome exige GitHub Pages (HTTPS) para instalar

Chrome **no permite** instalar aplicaciones ni accesos directos PWA desde archivos locales (`file://` o `content://`). Una vez publicada en **GitHub Pages** (`https://...`), Chrome activa el botón **Instalar** tanto en Windows como en Android.

## Publicar en GitHub Pages

1. Crea un repositorio público en GitHub (ej. `lab-fisica-particulas`) o abre el existente.
2. Sube **todos** los archivos de esta carpeta a la raíz (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png`, `.nojekyll`, `README.md`).
3. En **Settings → Pages**, elige **Deploy from a branch** → `main` → `/ (root)` → **Save**.
4. Abre `https://TU-USUARIO.github.io/lab-fisica-particulas/` en Chrome.
5. Pulsa **Instalar aplicación** en la portada (o menú `⋮` → *Instalar aplicación* / *Añadir a pantalla de inicio*).
