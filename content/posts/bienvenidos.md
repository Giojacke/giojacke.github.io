+++
title = "¡Bienvenidos a CodHector!"
date = 2026-12-11T20:00:00-05:00
draft = false
description = "Primer post del blog: qué vas a encontrar en CodHector y cómo está hecho."
tags = ["bienvenida", "hugo", "python"]
ShowToc = true
+++

¡Hola y bienvenidos! 🎉 Este es el primer post de **CodHector**, un blog de tecnología en español donde voy a compartir lo que aprendo sobre programación, automatización, inteligencia artificial, Power Platform y Python.

## ¿Qué vas a encontrar aquí?

- Guías paso a paso, sin relleno.
- Scripts y automatizaciones listos para usar.
- Experimentos con IA aplicada al trabajo diario.
- Trucos de Power Automate, Power Apps y Python.

## ¿Cómo está hecho este blog?

CodHector está construido con [Hugo](https://gohugo.io/), un generador de sitios estáticos muy rápido, y el tema [PaperMod](https://github.com/adityatelange/hugo-PaperMod). Se publica gratis en **GitHub Pages** con un flujo de GitHub Actions: cada vez que subo un cambio a `main`, el sitio se compila y se actualiza solo.

## Un poco de código para empezar

Como no podía faltar, aquí va un pequeño script en Python:

```python
from datetime import date


def saludar(nombre: str) -> str:
    """Devuelve un saludo personalizado."""
    hoy = date.today().strftime("%d/%m/%Y")
    return f"¡Hola, {nombre}! Hoy es {hoy}. Bienvenido a CodHector 🚀"


if __name__ == "__main__":
    print(saludar("lector"))
```

Pasa el cursor sobre el bloque y verás el botón para **copiar** el código.

## Lo que viene

En los próximos posts hablaré de automatización con Python y Power Automate. Si tienes un tema que te gustaría ver, ¡escríbeme!

Gracias por pasar por aquí. 💜
