---
title: "Hoja de referencia de Git en español (PDF gratis)"
date: 2026-12-12
description: "Los comandos de Git más usados, traducidos y explicados en español. Descarga la hoja en PDF y cópialos directo desde el blog."
tags: ["git", "github", "guías", "descargables"]
categories: ["Guías"]
author: "Hector"
ShowToc: true
TocOpen: false
draft: false
---

Si estás empezando con Git o simplemente nunca te acuerdas del comando exacto (a todos nos pasa 😅), esta hoja es para ti. Tomé la **Git Cheat Sheet de GitHub Education**, la traduje al español y le di el estilo de CodHector.

Aquí tienes cada comando dentro de su "consola": pasa el mouse por encima y dale a **Copiar**. Y si la prefieres impresa o en el celular, descárgala en PDF:

{{< descarga url="/descargas/hoja-referencia-git-codhector.pdf" texto="Descargar la hoja de Git en PDF" >}}

> **Tip:** lo que va entre corchetes `[ ]` lo reemplazas por tu propio valor. Por ejemplo, `git add [archivo]` → `git add index.html`.

## Instalación

Git funciona en Windows, Mac y Linux. Descárgalo desde el sitio oficial: [git-scm.com](https://git-scm.com). Si prefieres una interfaz gráfica, está [GitHub Desktop](https://desktop.github.com).

{{< terminal titulo="Verificar instalación" >}}
git --version | muestra la versión de Git instalada
{{< /terminal >}}

## Configuración

Configura la información de usuario que se usará en todos tus repositorios locales. Esto se hace **una sola vez**.

{{< terminal titulo="Configuración" >}}
git config --global user.name "[nombre apellido]" | define un nombre identificable para el crédito al revisar el historial de versiones
git config --global user.email "[email-válido]" | define el correo que se asociará a cada marcador del historial
git config --global color.ui auto | activa el coloreado automático de la línea de comandos para facilitar la revisión
{{< /terminal >}}

## Iniciar y clonar repositorios

{{< terminal titulo="Configuración e inicio" >}}
git init | inicializa un directorio existente como repositorio de Git
git clone [url] | descarga un repositorio completo desde una ubicación remota mediante su URL
{{< /terminal >}}

## Preparar e instantáneas (staging)

{{< terminal titulo="Preparar e instantáneas" >}}
git status | muestra los archivos modificados en el directorio de trabajo, preparados para tu próximo commit
git add [archivo] | agrega un archivo, tal como está ahora, a tu próximo commit (stage)
git reset [archivo] | quita un archivo del área de preparación conservando los cambios
git diff | diferencias de lo que ha cambiado pero no está preparado
git diff --staged | diferencias de lo que está preparado pero aún no se ha confirmado
git commit -m "[mensaje descriptivo]" | confirma el contenido preparado como una nueva instantánea (commit)
{{< /terminal >}}

## Ramas y fusiones

{{< terminal titulo="Ramas y fusiones" >}}
git branch | lista tus ramas; aparece un * junto a la rama activa
git branch [nombre-rama] | crea una nueva rama en el commit actual
git checkout [nombre-rama] | cambia a otra rama y la carga en tu directorio de trabajo
git merge [rama] | fusiona el historial de la rama indicada con la rama actual
git log | muestra todos los commits del historial de la rama actual
{{< /terminal >}}

## Inspeccionar y comparar

{{< terminal titulo="Inspeccionar y comparar" >}}
git log | muestra el historial de commits de la rama activa
git log ramaB..ramaA | muestra los commits de ramaA que no están en ramaB
git log --follow [archivo] | muestra los commits que modificaron el archivo, incluso tras renombrarlo
git diff ramaB...ramaA | muestra las diferencias de lo que está en ramaA y no en ramaB
git show [SHA] | muestra cualquier objeto de Git en un formato legible
{{< /terminal >}}

## Seguimiento de cambios de ruta

{{< terminal titulo="Cambios de ruta" >}}
git rm [archivo] | elimina el archivo del proyecto y prepara la eliminación para el commit
git mv [ruta-existente] [ruta-nueva] | cambia la ruta de un archivo existente y prepara el movimiento
git log --stat -M | muestra los registros de commits indicando las rutas que se movieron
{{< /terminal >}}

## Patrones para ignorar (.gitignore)

Crea un archivo llamado `.gitignore` en la raíz del proyecto con los patrones que quieras ignorar, usando nombres exactos o comodines:

```gitignore
logs/
*.notes
pattern*/
```

{{< terminal titulo="Ignorar archivos" >}}
git config --global core.excludesfile [archivo] | patrón de exclusión global para todos tus repositorios locales
{{< /terminal >}}

## Compartir y actualizar

{{< terminal titulo="Compartir y actualizar" >}}
git remote add [alias] [url] | agrega una URL de Git con un alias
git fetch [alias] | descarga todas las ramas de ese remoto
git merge [alias]/[rama] | fusiona una rama remota con tu rama actual para ponerla al día
git push [alias] [rama] | envía los commits de tu rama local a la rama del repositorio remoto
git pull | descarga y fusiona los commits de la rama remota de seguimiento
{{< /terminal >}}

## Reescribir el historial

⚠️ Úsalos con cuidado, sobre todo en ramas que comparten otras personas.

{{< terminal titulo="Reescribir el historial" >}}
git rebase [rama] | aplica los commits de la rama actual por delante de la rama indicada
git reset --hard [commit] | limpia el área de preparación y reescribe el árbol de trabajo desde el commit indicado
{{< /terminal >}}

## Commits temporales (stash)

{{< terminal titulo="Commits temporales" >}}
git stash | guarda los cambios modificados y preparados
git stash list | lista en orden de pila los cambios guardados
git stash pop | aplica al directorio de trabajo lo que está en la cima de la pila
git stash drop | descarta los cambios de la cima de la pila
{{< /terminal >}}

## El flujo del día a día

Si solo te vas a aprender cinco comandos, que sean estos:

{{< terminal titulo="Flujo diario" >}}
git pull | trae lo último del repositorio remoto
git status | revisa qué cambiaste
git add . | prepara todos los cambios
git commit -m "describe lo que hiciste" | guarda la instantánea
git push | súbelo al repositorio remoto
{{< /terminal >}}

---

¿Te sirvió? Guárdala, compártela con alguien que esté aprendiendo Git y sígueme como **CodHector** en TikTok y LinkedIn para más guías como esta. 💜

*Traducción basada en la Git Cheat Sheet de GitHub Education.*
