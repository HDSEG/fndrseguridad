# FNDR Seguridad — sitio estático listo para desplegar

Estos son los archivos del sitio, listos tal cual para GitHub + Vercel. No necesita build ni framework: es HTML/JS estático.

## Archivos
- `index.html` — la página completa
- `support.js` — runtime del sitio (no editar)
- `og-image.png`, `robots.txt`, `sitemap.xml` — assets de SEO

## Subir a GitHub
No tengo permiso para escribir directamente en tu repo, solo para leerlo. El repo `HDSEG/fndrseguridad` ya existe y está vacío. Para subir estos archivos:

1. Entra a github.com/HDSEG/fndrseguridad
2. "Add file" → "Upload files"
3. Arrastra los 5 archivos de esta carpeta (`index.html`, `support.js`, `og-image.png`, `robots.txt`, `sitemap.xml`)
4. Commit directo a `main`

(Alternativa con git local: clona el repo, copia estos archivos a la raíz, `git add . && git commit -m "sitio inicial" && git push`)

## Desplegar en Vercel
1. vercel.com → "Add New" → "Project"
2. Importa `HDSEG/fndrseguridad`
3. Framework Preset: **Other** (sin build command, sin output directory especial — Vercel sirve los archivos tal cual)
4. Deploy

Listo — quedará en una URL `*.vercel.app`. Para usar `fndrseguridad.cl`, agrégalo después en Vercel → Project → Settings → Domains.
