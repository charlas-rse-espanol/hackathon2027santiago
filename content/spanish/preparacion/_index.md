---
title: "Preparación para el hackathon"
meta_title: ""
description: "Programas y aplicaciones que es necesario instalar antes del hackathon"
layout: "about"
# save as draft
draft: false
---

A continuación se indican los programas y aplicaciones que es necesario instalar antes del taller. Todas son herramientas bastante extendidas, por lo que ante cualquier duda siempre es posible encontrar algún tutorial en YouTube con el paso a paso de la instalación. Los paquetes y librerías que usaremos los instalaremos durante el taller.

### Terminal y control de versiones

#### Instalar Bash

Si usas Linux o macOS, Bash viene por defecto, así que no tienes que hacer nada. Si usas Windows, puedes instalarlo a través de Git Bash (y así te queda instalado Git, que es el siguiente paso): <https://gitforwindows.org/>.

Si usas macOS, por defecto viene zsh. Los comandos funcionan igual. Si quieres cambiarte a Bash, ejecuta esto en tu Terminal:

```bash
chsh -s /bin/bash
```

Luego tienes que cerrar y volver a abrir la Terminal para que se actualice.

#### Instalar Git

Si usas macOS, Git debería venir instalado. De todos modos, puedes chequearlo ejecutando lo siguiente en la Terminal:

```bash
git --version
```

Si no lo tienes, puedes elegir alguna de las opciones que se muestran en la página de Git: <https://git-scm.com/downloads/mac>.

Si usas Windows, Git debería haber quedado instalado en el paso anterior al instalar Bash. Si no, puedes revisar las indicaciones en la página de Git: <https://git-scm.com/downloads/win>.

#### Crear una cuenta en GitHub

Si todavía no tienes una cuenta en [GitHub](https://github.com/), créate una. Te sugerimos pensar bien tu nombre de usuario, porque cambiarlo después hace que algunas cosas se rompan o se comporten de forma inesperada.

### Python

Si durante el hackathon te interesa trabajar en proyectos que usan Python, por favor revisa las siguientes instrucciones.

#### Instalar/actualizar Python

Puedes descargar la versión más reciente de Python desde <https://www.python.org/downloads/>. Si usas Windows, instala la versión que dice "Recommended".

#### Instalar uv

[uv](https://docs.astral.sh/uv/) es una herramienta para gestionar proyectos, entornos y paquetes de Python.

Si usas macOS o Linux, ejecuta esto en tu Terminal:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Si usas Windows, ejecuta esto en PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Luego cierra y vuelve a abrir la Terminal, y chequea que haya quedado instalado con:

```bash
uv --version
```

Si tienes problemas, puedes revisar otras opciones de instalación en <https://docs.astral.sh/uv/getting-started/installation/>.

#### Instalar/actualizar un IDE

Te sugerimos instalar un IDE para trabajar con Python. Uno de los más populares es **VS Code**, que puedes descargar desde <https://code.visualstudio.com/>. Pero también puedes usar [Positron](https://positron.posit.co/) (que sirve para R y Python) u otro que prefieras.

### R

Si durante el hackathon te interesa trabajar en proyectos que usan R, por favor revisa las siguientes instrucciones.

#### Instalar/actualizar R

Instala la versión más reciente de R desde <https://cran.r-project.org/>.

Personas que usan Windows: además de instalar la opción que dice **base**, instalen la que dice **RTools**.

#### Instalar/actualizar un IDE

Te sugerimos trabajar con un entorno de desarrollo integrado (IDE). Puedes usar el que prefieras, por ejemplo:

- **RStudio**: <https://posit.co/download/rstudio-desktop/>
- **Positron**: <https://positron.posit.co/>. Es el IDE más reciente de Posit y sirve tanto para R como para Python.

#### Opcional: crear una cuenta en Posit Cloud

[Posit Cloud](https://posit.cloud/) es el servicio en la nube de Posit, la empresa que desarrolla RStudio y Positron. Permite trabajar con R (y también con Python) directamente desde el navegador, sin instalar nada en tu computador. No es necesario crear una cuenta, pero te la sugerimos como alternativa en caso de que tengas problemas para instalar los programas anteriores.
