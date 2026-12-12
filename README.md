# CodHector

Blog de tecnología en español: programación, automatización, IA, Power Platform, Python y más.

🌐 **https://giojacke.github.io**

Hecho con [Hugo](https://gohugo.io/) (Extended) y el tema [PaperMod](https://github.com/adityatelange/hugo-PaperMod). Se publica gratis en GitHub Pages con GitHub Actions. No usa Node.js ni npm.

---

## Requisitos

| Herramienta | Cómo instalarla (Windows) |
|---|---|
| Git | `winget install --id Git.Git -e` |
| Hugo Extended | `winget install --id Hugo.Hugo.Extended -e` |

Comprueba que todo está bien con `hugo version` y `git --version`.

### Clonar el proyecto en otro equipo

El tema está como submódulo de git, así que clona con `--recurse-submodules`:

```bash
git clone --recurse-submodules https://github.com/Giojacke/giojacke.github.io.git
```

Si ya lo clonaste sin el tema: `git submodule update --init --recursive`.

---

## 1. Crear un post nuevo

```bash
hugo new content posts/mi-nuevo-post.md
```

Esto usa la plantilla `archetypes/posts.md` y crea `content/posts/mi-nuevo-post.md` con:

```toml
+++
title = 'Mi Nuevo Post'
date = 2026-12-11T20:00:00-05:00
draft = true          # ← cámbialo a false para publicarlo
description = "Resumen corto del post."
tags = ["python", "automatizacion"]
ShowToc = true
+++
```

- Escribe el contenido en Markdown debajo del bloque `+++`.
- Usa el nombre del archivo en minúsculas y con guiones: será la URL (`/posts/mi-nuevo-post/`).
- Las imágenes van en `static/images/` y se enlazan como `![texto](/images/foto.png)`.
- **El post no se publica mientras tenga `draft = true`.**

## 2. Previsualizar en tu computador

```bash
hugo server -D
```

Abre **http://localhost:1313/**. La página se recarga sola al guardar. La opción `-D` muestra también los borradores (`draft = true`). Para detener el servidor: `Ctrl + C`.

## 3. Publicar

```bash
git add .
git commit -m "Nuevo post: mi nuevo post"
git push
```

Al hacer `push` a `main`, GitHub Actions compila el sitio y lo publica. Tarda 1–2 minutos. Puedes seguir el progreso en la pestaña **Actions** del repositorio.

---

## Personalización rápida

| Qué | Dónde |
|---|---|
| Título, menú, portada, redes sociales | `hugo.toml` |
| Colores, logo, tipografía | `assets/css/extended/codhector.css` |
| Página "Sobre mí" | `content/sobre-mi.md` |
| Plantilla de posts nuevos | `archetypes/posts.md` |
| Workflow de publicación (versión de Hugo) | `.github/workflows/hugo.yml` → `HUGO_VERSION` |

**Activar TikTok o LinkedIn:** en `hugo.toml`, busca los bloques `[[params.socialIcons]]` comentados, quita los `#` y pon tu URL.

**Actualizar el tema PaperMod:**

```bash
git submodule update --remote --merge themes/PaperMod
git add themes/PaperMod
git commit -m "Actualizar PaperMod"
git push
```

---

## 4. Usar un dominio propio (en el futuro)

1. Compra un dominio (por ejemplo `codhector.com`).
2. Crea el archivo `static/CNAME` con **solo** tu dominio en una línea:

   ```text
   codhector.com
   ```

3. En `hugo.toml` cambia `baseURL = "https://codhector.com/"`.
4. En el panel DNS de tu proveedor de dominio:
   - **Dominio raíz** (`codhector.com`): crea registros `A` apuntando a
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
     (y opcionalmente `AAAA` a `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`).
   - **Subdominio `www`**: crea un registro `CNAME` apuntando a `giojacke.github.io`.
5. En GitHub: **Settings → Pages → Custom domain**, escribe tu dominio, guarda y, cuando el DNS propague (puede tardar horas), activa **Enforce HTTPS**.
6. Haz `git add`, `commit` y `push`.

> Recomendado: verifica el dominio en **Settings (de tu cuenta) → Pages → Verified domains** para evitar que otra persona lo use.

---

## Seguridad

- No guardes tokens, contraseñas ni claves en este repositorio. El `.gitignore` ya excluye `.env`, `*.key`, `*.pem`, etc.
- El workflow solo usa acciones oficiales de GitHub y descarga Hugo de sus releases oficiales.
- La carpeta `public/` se genera al compilar y **no** se sube al repo.
