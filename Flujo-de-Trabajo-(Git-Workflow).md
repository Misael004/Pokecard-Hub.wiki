# 🔄 Página 4: Flujo de Trabajo (Git Workflow)

Para que **PokéCard Hub** crezca de forma ordenada, todos los entrenadores debemos seguir el mismo "camino de evolución" al programar. Este flujo garantiza que el código en la rama principal (`main`) siempre sea estable, funcional y profesional.

---

## 🏆 Reglas de Oro (Innegociables)

Para mantener la paz en el repositorio, todo entrenador debe jurar cumplir estas tres reglas:

* **🚫 Prohibido hacer push directo a `main`:** Nadie escribe directamente en la rama principal. Todo cambio debe nacer en una rama secundaria.
* **🌿 Ramas por Tarea:** Siempre crea una rama nueva para cada misión siguiendo el formato `nombre-tarea` (ejemplo: `maquetacion-footer` o `fix-logo-animado`).
* **👀 Revisión del Líder:** Los Pull Requests (PR) son la aduana del proyecto. Deben ser revisados y aprobados por el **Líder 👑** antes de fusionarse.

---

## 🛡️ Manual de Supervivencia (Protocolo de Inicio)

Sigue estos pasos técnicos cada vez que inicies una nueva jornada de trabajo en tu entorno local.

### 2. Configuración e Inicio en VS Code
Abre Visual Studio Code, presiona `Ctrl + Ñ` para abrir la terminal integrada y ejecuta estos comandos para preparar tu entorno:

* **A. Identificación:** `git config --global user.name "Tu Nombre de GitHub"`
  `git config --global user.email "tu@email.com"`
* **B. Clonación:** `git clone https://github.com/USUARIO/pokemon-tcg-hub.git`
* **C. Acceso:** `cd pokemon-tcg-hub`
* **D. Apertura de carpeta:** `code . -r`
* **E. Inicialización:** `git init` (Solo si es necesario sincronizar el rastreo local).

### 3. Sincronización y Creación de Rama
Para no arruinar el trabajo de tus compañeros, crea tu propio universo paralelo de trabajo:

* **A. Actualización:** `git pull origin main` (Trae lo último del proyecto principal).
* **B. Nueva Rama:** `git checkout -b nombre-de-tu-tarea`
  *(Ejemplo: `git checkout -b implementacion-navbar`)*.

---

## 📝 Guía de Commits (Nomenclatura Oficial)

No uses mensajes genéricos como "cambios". Para que el historial sea profesional y fácil de entender, utilizamos **prefijos**:

| Prefijo | Cuándo usarlo | Ejemplo de mensaje |
| :--- | :--- | :--- |
| **`Feat:`** | Para nuevas funcionalidades o componentes. | `Feat: Añadido sistema de filtros avanzado` |
| **`Fix:`** | Para corregir errores o bugs visuales. | `Fix: Corregido error de salto en el Navbar` |
| **`Docs:`** | Para cambios exclusivos en la Wiki o README. | `Docs: Actualizada la guía de estilos de color` |
| **`Style:`** | Cambios de diseño (CSS/Sass) que no afectan la lógica. | `Style: Ajustado el espaciado de las cartas` |

---

## 🚀 El Camino al "Merge" (Pull Request)

Una vez que tu tarea esté terminada y probada:

1.  **Sube tus cambios:** ```bash
    git add .
    git commit -m "Prefijo: Descripción de lo que hiciste"
    git push origin nombre-de-tu-rama
    ```
2.  **Solicita la unión (PR):** Ve a la web de GitHub y presiona **"Compare & pull request"**.
3.  **La Revisión:** El Líder revisará tu código. Si hay correcciones, las haces en tu PC, haces `push` de nuevo y el PR se actualizará solo.
4.  **Fusión:** Cuando aparezca el check verde ✅, el Líder hará el **Merge** y tu trabajo será oficial.

---

> **Nota del Proyecto:** "Trabajar en equipo es compartir conocimiento y respetar el flujo establecido. ¡Buena suerte con tu tarea!"