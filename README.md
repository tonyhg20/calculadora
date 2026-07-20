# Método de las Cajas — Calculadora Visual de Multiplicaciones

Una herramienta educativa interactiva para aprender y practicar el **Método de las Cajas** (Box Method) para multiplicación, diseñada específicamente para adolescentes con **TEA nivel 1** (Trastorno del Espectro Autista).

👉 **https://tonyhg20.github.io/calculadora/**

---

## 📖 ¿Qué es el Método de las Cajas?

Es una forma visual y estructurada de resolver multiplicaciones grandes. En lugar de hacer la multiplicación tradicional de una sola vez, se descompone cada número por su **valor posicional** (unidades, decenas, centenas...), se multiplican en una cuadrícula y luego se suman los resultados parciales.

### Ejemplo: 345 × 127

```
  345 = 300 + 40 + 5
× 127 = 100 + 20 + 7
──────────────────
        300 × 100 = 30000
        300 ×  20 =  6000
        300 ×   7 =  2100
         40 × 100 =  4000
         40 ×  20 =   800
         40 ×   7 =   280
          5 × 100 =   500
          5 ×  20 =   100
          5 ×   7 =    35
──────────────────
           TOTAL = 43815
```

---

## 🎯 Funcionalidades

### 4 Etapas de Aprendizaje

| Etapa | Descripción |
|-------|-------------|
| **Configurar** | Elegí la multiplicación (personalizada o ejemplos rápidos) |
| **Separar** | Descomponé cada número en dígitos y descubrí su valor posicional |
| **Multiplicar** | Completá las cajas de la cuadrícula |
| **Sumar** | Sumá los resultados parciales columna por columna |

### Características para TEA Nivel 1

Basado en las pautas **W3C COGA (Cognitive Accessibility)**:

- 🧠 **Modo Enfocado** — oculta la tabla pitagórica y paneles secundarios para eliminar distracciones
- 👆 **Dígitos clickables** — tocá cada dígito del número original y descubrí qué posición ocupa
- 📊 **Tabla de descomposición** — visualización estructurada con colores por valor posicional
- ➕ **Fila de "llevo"** — aprendé a llevar números en sumas con inputs dedicados
- 🔤 **Tipografía Lexend** — diseñada para reducir estrés visual y mejorar legibilidad
- 🎯 **Feedback inmediato** — verificaciones en tiempo real con colores (verde = correcto, rojo = revisar)
- 🔄 **Sin pérdida de progreso** — restablecés la tabla sin perder tu multiplicación
- 📱 **Responsiva** — funciona en desktop, tablet y mobile

---

## 🚀 Cómo usar

1. Abrí **https://tonyhg20.github.io/calculadora/** en el navegador
2. Escribí tu multiplicación o elegí un ejemplo rápido
3. Tocá **"Vamos a multiplicar"**
4. Seguí las 4 etapas paso a paso
5. ¡Celebrá cuando llegues al resultado!

### Controles

| Control | Función |
|---------|---------|
| **Modo Enfocado** | Oculta/muestra la barra lateral |
| **Restablecer tabla** | Limpia la selección de la tabla pitagórica |
| **Restablecer multiplicación** | Vuelve al inicio y borra todo |
| Tabla Pitagórica | Seleccioná fila y columna para ver resultados |

---

## 🛠 Tecnologías

- **HTML5** + **CSS3** + **JavaScript** (ES6+) — vanilla, sin dependencias
- **Tailwind CSS** (CDN) — estilos utilitarios
- **Font Awesome 6** (CDN) — iconografía
- **Lexend** — tipografía de Google Fonts
- **GitHub Pages** — hosting

---

## 🧠 Accesibilidad Cognitiva

Este proyecto sigue las recomendaciones de la **W3C Cognitive and Learning Disabilities Accessibility Task Force (COGA)**:

- [Making Content Usable for People with Cognitive and Learning Disabilities](https://www.w3.org/TR/coga-usable/)
- [Cognitive Accessibility Guidance](https://www.w3.org/WAI/WCAG2/supplemental/#cognitiveaccessibilityguidance)

### Principios aplicados

1. **Help Users Focus** — sin animaciones distractivas, modo enfocado, caminos cortos
2. **Use Clear Content** — instrucciones de 1-2 oraciones, lenguaje literal, español estándar
3. **Help Users Avoid Mistakes** — feedback inmediato, auto-validación, colores de estado
4. **Don't Rely on Memory** — la tabla de descomposición siempre visible, carry explícito
5. **Support Adaptation** — modo enfocado, controles predecibles

---

## 📦 Desarrollo Local

```bash
# Clonar el repo
git clone https://github.com/tonyhg20/calculadora.git

# Abrir directamente (no necesita build)
cd calculadora
open index.html
```

No requiere build steps, npm, ni servidor. Es HTML estático.

---

## 📄 Licencia

MIT
