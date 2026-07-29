# Hub del portafolio

Sitio estático de una sola página. Sin build, sin dependencias, sin framework:
un archivo HTML con el CSS embebido.

## Estructura del repositorio

```
juanabarmo10.github.io/
├── index.html              # el hub completo (HTML + CSS embebido)
├── CNAME                   # una línea: tu dominio, sin https://
├── README.md
├── cv/
│   └── cv-juan-2026.pdf    # versionar el CV aquí: link estable, siempre vigente
└── assets/
    ├── favicon.svg
    ├── og.png              # 1200×630 — lo que se ve al compartir el link
    └── proyectos/
        ├── siata-portada.png
        └── crypto-portada.png
```

Cuando el sitio crezca (una página por proyecto, por ejemplo), separa el CSS a
`styles.css` y agrega `proyectos/siata.html`. No antes: un archivo se mantiene
solo.

## Publicar en GitHub Pages

```bash
# 1. El repositorio debe llamarse exactamente [usuario].github.io
git init
git add .
git commit -m "Hub del portafolio"
git branch -M main
git remote add origin git@github.com:[usuario]/[usuario].github.io.git
git push -u origin main
```

Luego, en el repo: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
En dos o tres minutos queda en `https://[usuario].github.io`.

## Dominio propio

1. Compra el dominio (Namecheap, Porkbun; ~USD 12/año para un `.dev` o `.com`).
2. Crea el archivo `CNAME` en la raíz con una sola línea: `tudominio.com`
3. En el panel DNS del registrador:

   | Tipo | Nombre | Valor |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | [usuario].github.io |

4. De vuelta en Settings → Pages, escribe el dominio y activa **Enforce HTTPS**
   (la casilla aparece cuando el certificado ya se emitió, puede tardar una hora).

## Ver los cambios localmente

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Notas de diseño

- **Paleta**: papel de registrador de banda (el papel verde-gris de un
  pluviógrafo), grafito, y rojo de plumín reservado exclusivamente para el
  umbral. Ese rojo aparece en tres lugares del sitio; si aparece en un cuarto,
  quítalo de otro.
- **Tipografías**: Archivo (títulos), Source Serif 4 (texto), IBM Plex Mono
  (etiquetas y metadatos). Las tres desde Google Fonts.
- **Elemento firma**: la traza que cruza el umbral en el encabezado. Es el
  argumento del portafolio dibujado — excedencia de umbral es literalmente
  alerta temprana, y también es una señal de mercado. Todo lo demás está
  deliberadamente callado para que esa gráfica sea lo único que se recuerde.
- El sitio respeta `prefers-reduced-motion` y tiene foco visible por teclado.
