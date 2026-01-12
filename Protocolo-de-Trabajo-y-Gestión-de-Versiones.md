# 🚀 Protocolo de Trabajo y Maestría en GitHub (Estándar Universal)

Este documento establece el flujo de trabajo oficial para cualquier desarrollador que se una al proyecto. Sigue estas instrucciones para asegurar una integración limpia y profesional de tu código.

---

## 🛠️ Parte 1: Manual de Supervivencia (Protocolo de Inicio)
Sigue este "ritual" cada vez que comiences una nueva tarea en tu ordenador.

### 1. Requisitos Previos (Instalación)
Antes de tocar el código, verifica que tu entorno esté listo:
* **Node.js:** [https://nodejs.org/](https://nodejs.org/) (Instala la versión **LTS**).
* **Git:** [https://git-scm.com/](https://git-scm.com/) (Sistema de control de versiones).
* **VS Code Extension:** Se recomienda instalar **GitHub Actions** para monitorear procesos.

### 2. Configuración e Inicio en VS Code
Abre Visual Studio Code, presiona `Ctrl + Ñ` para abrir la terminal e inicia tu sesión local:

* **A. Identifícate:** `git config --global user.name "Tu Nombre de GitHub"`
  `git config --global user.email "tu-correo@ejemplo.com"`
* **B. Clona el repositorio:** `git clone https://github.com/USUARIO/pokemon-tcg-hub.git`
* **C. Entra en la carpeta:** `cd pokemon-tcg-hub`
* **D. Abre el entorno:** `code . -r`
* **E. Inicializa Git:** `git init` (Solo si el clon no lo hizo automáticamente).

### 3. Sincronización y Creación de Rama
**Regla de Oro:** Nunca trabajes directamente sobre `main`. Crea siempre un "universo paralelo":
* **A. Bajar cambios recientes:** `git pull origin main` (Fundamental para evitar conflictos).
* **B. Crear rama propia:** `git checkout -b nombre-de-tu-tarea`
  *(Ejemplo: `git checkout -b ajuste-filtros` o `git checkout -b nueva-seccion-noticias`)*.

### 4. Instalación de Herramientas y Encendido
* **A. Cargar dependencias:** `npm install` (Esto descarga Vite, Bootstrap y Sass).
* **B. Lanza el servidor local:** `npm run dev`
* **Visualización:** Abre `http://localhost:5173` en tu navegador para ver tus cambios en vivo.

---

## 🏛️ Parte 2: Gestión Profesional del Proyecto (Conceptos Clave)

Para trabajar en equipo de forma eficiente, utilizamos las siguientes herramientas de GitHub:

### 🚩 1. Issues (Gestión de Tareas)
Un **Issue** es una unidad de trabajo. Si encuentras un error o tienes una idea:
* Crea un Issue describiendo el problema.
* Etiquétalo correctamente (ej: `bug`, `enhancement`, `help wanted`).
* Así, el Líder podrá asignarte la tarea formalmente.

### 📊 2. Projects (Tablero de Control)
Nuestro tablero visual organiza el flujo de trabajo en tres columnas:
* **To-Do:** Tareas listas para empezar.
* **In Progress:** Tareas que se están desarrollando actualmente.
* **Done:** Tareas finalizadas y aprobadas.
* *Mantén tu tarjeta actualizada para que el equipo conozca tu progreso.*

### 🔄 3. Pull Requests (Solicitud de Fusión)
Cuando termines tu tarea y hagas `git push origin tu-rama`, debes ir a la web de GitHub y abrir un **Pull Request (PR)**.
* **¿Qué hace?** Pide permiso al Líder para unir tus cambios al proyecto principal (`main`).
* **Revisión:** El código será revisado. Si hay sugerencias, corrígelas en tu PC y vuelve a subir cambios; el PR se actualizará solo.
* **Merge:** Una vez aprobado, el Líder fusionará tu código.

### 🤖 4. Actions (Automatización)
Al abrir un PR, **GitHub Actions** ejecutará pruebas automáticas.
* Si aparece un check verde (✅), el código es seguro. 
* Si aparece una cruz roja (❌), revisa tu código, ¡algo está rompiendo el sistema!

### 📖 5. Wiki (Documentación)
Este espacio es nuestra fuente de verdad. Consulta la Wiki para:
* Ver la **Guía de Estilos** (Colores y fuentes).
* Entender la **Estructura de Archivos** (Dónde guardar cada cosa).

---

## 💡 Mejores Prácticas
1. **Mensajes de Commit Claros:** En lugar de `cambios`, usa `Feat: Añadido sistema de búsqueda` o `Fix: Corregido error en el logo`.
2. **Sincronización Constante:** Haz `git pull origin main` frecuentemente para que tu rama no se quede atrás respecto al trabajo de tus compañeros.
3. **Código Limpio:** Sigue los estándares de la Guía de Estilos para que el código parezca escrito por una sola persona.

---
> **Nota del Proyecto:** "Trabajar en equipo es compartir conocimiento y respetar el flujo establecido. ¡Buena suerte con tu tarea!"