#  Cyber-Distortion Dashboard

Una interfaz web moderna, elegante y estilizada con temática de distorsión y estética Cyberpunk. Este proyecto transforma una estructura clásica de tarjetas en una experiencia visual fluida utilizando efectos de cristalografía (*glassmorphism*), animaciones de fondo líquidas y efectos reactivos al cursor.

---

##  Características Principales

*   **Fondo Dinámico:** Animación de degradado suave de 400% de tamaño que simula un entorno líquido y oscuro.
*   **Filtro de Interferencia:** Capa sutil de líneas de escaneo de pantalla (*scanlines*) para la atmósfera de distorsión.
*   **Efecto Glassmorphism:** Tarjetas con fondos semitransparentes y desenfoque de fondo (`backdrop-filter: blur`).
*   **Hovers Reactivos:** Elevación de tarjetas con aberración cromática simulada (doble sombra neón cian y rosa).
*   **Tipografía Premium:** Fuentes limpias para el sistema y estilo monoespaciado elegante para bloques de código.

---

## Paleta de Colores

| Elemento | Color Hexadecimal | Representación Visual |
| :--- | :--- | :--- |
| **Fondo Base** | `#090d16` a `#111827` | 🌑 Oscuro Profundo |
| **Títulos Principales** | `#06b6d4` | 💎 Cian Neón |
| **Subtítulos** | `#10b981` | ✳️ Verde Esmeralda |
| **Acento / Hover** | `#f43f5e` | 🍇 Rosa Distorsión |

---

##  Vista Previa del Código

El diseño se basa puramente en CSS moderno nativo sin dependencias externas. Aquí un vistazo a las animaciones principales:

```css
@keyframes distorsionFondo {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}

.card:hover {
    transform: translateY(-7px) scale(1.02);
    box-shadow: 0 15px 30px rgba(244, 63, 94, 0.2), 
                -5px 0 15px rgba(6, 182, 212, 0.2);
}