# 🎨 Guía de Estilos - PokéCard Hub

Esta página define la identidad visual y técnica de nuestra plataforma. Es el "Libro de Reglas" que todos los entrenadores deben seguir para garantizar una experiencia coherente y profesional.

---

## 🔴 1. Paleta de Colores Extendida
Hemos diseñado un sistema de colores que equilibra la energía de Pokémon con la legibilidad de una aplicación moderna.

### A. Colores de Identidad (Brand Colors)
| Color | Variable CSS | Hexadecimal | Aplicación |
| :--- | :--- | :--- | :--- |
| **Rojo Maestro** | `--poke-red` | `#FF0000` | Marca principal, botones de acción y acentos. |
| **Rojo Oscuro** | `--poke-red-dark` | `#CC0000` | Estado `:hover` y bordes de elementos activos. |
| **Azul Profundo** | `--poke-blue` | `#3B4CCA` | Títulos secundarios y navegación secundaria. |
| **Amarillo Eléctrico**| `--poke-yellow` | `#FFDE00` | Resaltados, estrellas de rareza y alertas. |
| **Dorado Premium** | `--poke-gold` | `#B3A125` | Bordes de cartas especiales y logros. |

### B. Colores de Interfaz (UI & Neutrals)
| Color | Variable CSS | Hexadecimal | Aplicación |
| :--- | :--- | :--- | :--- |
| **Negro Carbón** | `--poke-dark` | `#212529` | Texto principal y fondos oscuros. |
| **Gris Acero** | `--poke-gray` | `#6C757D` | Texto secundario y placeholders. |
| **Hueso (Light)** | `--poke-light` | `#F8F9FA` | Fondo general de la web y secciones. |
| **Blanco Puro** | `--white` | `#FFFFFF` | Fondo de tarjetas y campos de entrada. |

### C. Tipos de Energía (Status Colors)
Utilizados en badges y filtros para identificar rápidamente el tipo de Pokémon:
* **Fuego 🔥:** `#EE8130` (`--type-fire`)
* **Agua 💧:** `#6390F0` (`--type-water`)
* **Planta 🌿:** `#7AC74C` (`--type-grass`)
* **Eléctrico ⚡:** `#F7D02C` (`--type-electric`)
* **Psíquico 🔮:** `#F95587` (`--type-psychic`)
* **Lucha 👊:** `#C22E28` (`--type-fighting`)

---

## 🔠 2. Tipografía (Lillie's Choice 👒)
La jerarquía visual se basa en dos fuentes principales cargadas desde Google Fonts:

1. **Títulos (`--font-titles`):** Montserrat (Bold). Se usa para `h1` hasta `h3` y nombres de cartas.
2. **Cuerpo (`--font-main`):** Open Sans (Regular). Se usa para descripciones, textos largos y navegación.
3. **Escala:**
   - `h1`: 2.5rem (Títulos de página).
   - `h5`: 1.25rem (Títulos de cartas).
   - `p`: 1rem (Texto estándar).

---

## 🔘 3. Componentes Estándar

### Tarjetas de Juego (Master Card)
* **Bordes:** Clase `.rounded-4` (1rem).
* **Sombra:** `.shadow-sm` por defecto; `.shadow-lg` con transición de 0.3s en hover.
* **Ratio:** Las imágenes de las cartas deben usar siempre `.ratio-3x4` para evitar estiramientos.

### Botones
* **Primarios:** `.btn-danger.rounded-pill` (Botón rojo redondeado).
* **Acción Social:** `.btn-link.text-danger` (Para "Me gusta" y "Compartir").

---

## 🛠️ 4. Implementación en Código
Todos los entrenadores deben incluir estas variables en su CSS local o usar el archivo global `src/css/style.css`:

```css
:root {
    /* Brand */
    --poke-red: #FF0000;
    --poke-blue: #3B4CCA;
    --poke-yellow: #FFDE00;
    
    /* Neutrals */
    --poke-dark: #212529;
    --poke-light: #F8F9FA;
    
    /* Fonts */
    --font-titles: 'Montserrat', sans-serif;
    --font-main: 'Open Sans', sans-serif;
}