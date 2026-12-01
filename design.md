# Especificación de Diseño Estético (Design System)

## 1. Filosofía y Referencias
- **Temática:** Ilustración editorial y maquillaje de alta gama inspirada en la estética K-Beauty de Seúl (piel luminosa "glass skin", envases minimalistas de lujo y trazos delicados).
- **Inspiración:** Limpieza visual tipo Apple.com combinada con la delicadeza editorial y los tonos suaves de marcas de cosmética coreana de alta gama.

## 2. Paleta de Colores (Variables CSS)
- **Fondo Principal (`--bg-primary`):** `#FDF9FA` (Rosa marfil muy suave, luminoso y cálido).
- **Fondo Secundario / Tarjetas (`--bg-surface`):** `#FFFFFF` (Blanco puro con bordes sutiles y sombras delicadas).
- **Texto Principal (`--text-primary`):** `#1E1B20` (Carbón ciruela oscuro para buena lectura sin dureza).
- **Texto Secundario (`--text-secondary`):** `#6E6570` (Gris violáceo suave para subtítulos y descripciones).
- **Color de Acento (`--accent-color`):** `#C85A7C` (Rosa frambuesa sofisticado / *blush* de alta gama).
- **Acento Hover (`--accent-hover`):** `#A94464`.
- **Acento Secundario / Detalle (`--accent-soft`):** `#F6E4EA` (Rosa pastel para etiquetas y fondos suaves).
- **Bordes (`--border-light`):** `#EBDCE2`.

## 3. Tipografía (Google Fonts vía `@import` en CSS)
- **Títulos y Display:** `'Cormorant Garamond', serif` (Aporta aire de alta costura y editorial).
- **Cuerpo e Interfaz:** `'Plus Jakarta Sans', sans-serif` (Limpia, moderna y muy legible para textos y menús).
- **Escala:**
  - Títulos Hero: `3.5rem`, peso `600`, interlineado `1.08`.
  - Títulos de Sección: `2.25rem`, peso `600`.
  - Cuerpo de texto: `1rem`, peso `400`, interlineado `1.65`.

## 4. Arquitectura y Layout
- **Modelo de Caja:** `box-sizing: border-box` global.
- **Maquetación:** **Flexbox** (`display: flex`) para cabecera, navegación, rejilla de ilustraciones/artículos, barra lateral y pie de página.
- **Contenedor Principal:** Ancho fluido entre `1000px` (`min-width`) y `1600px` (`max-width`, dentro del rango `1000px–2000px`) centrado con `margin: 0 auto`.
- **Unidades:** `px` para medidas estructurales/globales (bordes, radios, paddings de contenedor, botón fijo) y `rem`/`em`/`%` para tipografía y componentes internos.

## 5. Componentes Clave
- **Cabecera y Menú:** Barra superior translúcida con submenú desplegable mediante CSS3 (`:hover`, opacidad y desplazamiento suave).
- **Artículos / Ilustraciones:** Tarjetas repetidas en Flexbox con ilustración o escena estética, atributo `alt` descriptivo, categoría, título y resumen.
- **Barra Lateral (`aside`):** Bloques de información editorial, categorías de maquillaje/ilustración y nota sobre la guía de estilo.
- **Botón Flotante:** Posicionado con `position: fixed` en la esquina inferior derecha (`bottom: 24px; right: 24px`).