# 🎮 Pac-Man Mejorado

Un clon moderno y mejorado del clásico juego Pac-Man, desarrollado completamente en HTML5, CSS3 y JavaScript vanilla. Este proyecto incluye gráficos mejorados, efectos visuales avanzados, y una experiencia de juego completamente renovada.

## 📋 Tabla de Contenidos

- [Características](#-características)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Instalación](#-instalación)
- [Cómo Jugar](#-cómo-jugar)
- [Controles](#-controles)
- [Mecánicas del Juego](#-mecánicas-del-juego)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Arquitectura del Código](#-arquitectura-del-código)
- [API y Funciones Principales](#-api-y-funciones-principales)
- [Personalización](#-personalización)
- [Troubleshooting](#-troubleshooting)
- [Contribuciones](#-contribuciones)
- [Créditos](#-créditos)

## ✨ Características

### 🎯 **Gameplay Clásico Mejorado**
- **Generación Procedural de Mapas**: Cada partida es única con mapas generados aleatoriamente
- **Sistema de Puntuación Avanzado**: Puntos por pastillas normales (10) y especiales (50)
- **Múltiples Fantasmas**: 3 fantasmas con IA básica y comportamientos únicos
- **Casa de Fantasmas**: Zona segura donde los fantasmas reaparecen

### 🎨 **Efectos Visuales Avanzados**
- **Diseño Retro-Futurista**: Interfaz inspirada en los años 80 con toques modernos
- **Animaciones CSS**: Efectos de partículas flotantes y transiciones suaves
- **Canvas 2D Mejorado**: Renderizado con sombras, gradientes y efectos de brillo
- **Responsive Design**: Adaptable a diferentes tamaños de pantalla
- **Fuentes Personalizadas**: Orbitron y Press Start 2P para autenticidad retro

### 🚀 **Características Técnicas**
- **Sin Dependencias Externas**: JavaScript vanilla puro
- **Optimización de Rendimiento**: Bucle de juego eficiente con requestAnimationFrame
- **Validación de Mapas**: Algoritmo BFS para asegurar accesibilidad completa
- **Sistema de Estados**: Manejo robusto del estado del juego
- **Eventos de Teclado**: Controles responsivos y fluidos

## 🛠️ Tecnologías Utilizadas

- **Frontend**: HTML5, CSS3, JavaScript ES6+
- **Gráficos**: Canvas 2D API
- **Animaciones**: CSS Animations, requestAnimationFrame
- **Fuentes**: Google Fonts (Orbitron, Press Start 2P)
- **Efectos Visuales**: CSS Gradients, Shadows, Filters
- **Responsive Design**: CSS Media Queries
- **Algoritmos**: Breadth-First Search (BFS)

## 📦 Instalación

### Opción 1: Descarga Directa
1. Descarga el archivo `pacman_mejora.html`
2. Abre el archivo en tu navegador web preferido
3. ¡Disfruta del juego!

### Opción 2: Clonar el Repositorio
```bash
git clone https://github.com/Miguelang-c/PACMAN---Mejora.git
cd pacman-mejorado
# Abre pacman_mejora.html en tu navegador
```

### Opción 3: Servidor Local (Recomendado para Desarrollo)
```bash
# Con Python 3
python -m http.server 8000

# Con Node.js
npx serve .

# Con PHP
php -S localhost:8000
```

Luego abre `http://localhost:8000` en tu navegador.

## 🎮 Cómo Jugar

### **Objetivo**
Come todas las pastillas (puntos blancos) y pastillas especiales (puntos dorados) del mapa para ganar.

### **Elementos del Juego**
- **Pac-Man (Amarillo)**: Tu personaje controlable
- **Puntos Blancos**: Pastillas normales que valen 10 puntos
- **Puntos Dorados**: Pastillas especiales que valen 50 puntos y te dan invencibilidad
- **Fantasmas**: Enemigos que te persiguen (rojo, naranja, cian)
- **Muros Azules**: Obstáculos que no puedes atravesar
- **Casa de Fantasmas**: Zona donde los fantasmas reaparecen

### **Puntuación**
- **Pastilla Normal**: 10 puntos
- **Pastilla Especial**: 50 puntos
- **Comer Fantasma**: 100 puntos (solo cuando eres invencible)

## ⌨️ Controles

| Tecla | Acción |
|-------|--------|
| **↑** | Mover hacia arriba |
| **↓** | Mover hacia abajo |
| **←** | Mover hacia la izquierda |
| **→** | Mover hacia la derecha |

## 🎯 Mecánicas del Juego

### **Sistema de Invencibilidad**
- **Activación**: Come una pastilla especial (punto dorado)
- **Duración**: 5 segundos
- **Efectos**: 
  - Los fantasmas se vuelven azules y vulnerables
  - Puedes comer fantasmas para ganar 100 puntos
  - Los fantasmas comidos regresan a su casa

### **Generación de Mapas**
- **Tamaño**: 15x15 celdas
- **Muros**: 30% de probabilidad de generación
- **Validación**: Algoritmo BFS asegura que todo el mapa sea accesible
- **Casa de Fantasmas**: 5x3 celdas en el centro del mapa

### **IA de Fantasmas**
- **Movimiento**: Aleatorio en las 4 direcciones
- **Frecuencia**: Cada 200ms
- **Colisiones**: Detectan muros y límites del mapa
- **Respawn**: Regresan a la casa después de ser comidos

## 📁 Estructura del Proyecto

```
pacman_mejorado/
├── pacman_mejora.html          # Archivo principal del juego
├── README.md                   # Este archivo de documentación
└── assets/                     # Carpeta de recursos (opcional)
    ├── images/                 # Imágenes del proyecto
    ├── sounds/                 # Efectos de sonido
    └── docs/                   # Documentación adicional
```

## 🏗️ Arquitectura del Código

### **Organización por Módulos**

```javascript
// ========================================
// VARIABLES GLOBALES DEL JUEGO
// ========================================
// Configuración, estado del juego, personajes

// ========================================
// FUNCIONES UTILITARIAS
// ========================================
// Funciones auxiliares y helpers

// ========================================
// GENERACIÓN DEL MAPA
// ========================================
// Creación y validación del mapa del juego

// ========================================
// RENDERIZADO DEL JUEGO
// ========================================
// Dibujo de todos los elementos visuales

// ========================================
// LÓGICA DEL JUEGO
// ========================================
// Mecánicas, colisiones, puntuación

// ========================================
// MANEJO DE EVENTOS
// ========================================
// Controles de teclado y entrada

// ========================================
// BUCLE PRINCIPAL DEL JUEGO
// ========================================
// Loop principal de renderizado

// ========================================
// EFECTOS VISUALES
// ========================================
// Partículas y efectos especiales

// ========================================
// INICIALIZACIÓN DEL JUEGO
// ========================================
// Configuración inicial y setup
```

### **Flujo de Datos**
```
Inicialización → Generación de Mapa → Bucle de Juego → Eventos de Usuario → Actualización de Estado → Renderizado
```

## 🔧 API y Funciones Principales

### **Generación de Mapas**
```javascript
/**
 * Genera el mapa del juego de forma aleatoria
 * @returns {void}
 */
function generateMap()

/**
 * Valida que todo el mapa sea accesible usando BFS
 * @returns {void}
 */
function validateMapAccessibility()

/**
 * Crea la casa de fantasmas en el centro del mapa
 * @returns {void}
 */
function createGhostHouse()
```

### **Renderizado**
```javascript
/**
 * Dibuja todo el mapa del juego con efectos visuales
 * @returns {void}
 */
function drawMap()

/**
 * Dibuja Pac-Man con dirección visual y animación de boca
 * @returns {void}
 */
function drawPacMan()

/**
 * Dibuja todos los fantasmas con efectos visuales
 * @returns {void}
 */
function drawGhosts()
```

### **Lógica del Juego**
```javascript
/**
 * Mueve a Pac-Man en la dirección especificada
 * @param {number} dx - Cambio en coordenada x
 * @param {number} dy - Cambio en coordenada y
 * @returns {void}
 */
function movePacMan(dx, dy)

/**
 * Verifica si el juego ha terminado por colisión con fantasma
 * @returns {void}
 */
function checkGameOver()

/**
 * Verifica si el jugador ha ganado el juego
 * @returns {void}
 */
function checkWinCondition()
```

## 🎨 Personalización

### **Colores del Juego**
Modifica las variables CSS en la sección `:root`:

```css
:root {
  --primary-bg: #0a0a0a;           /* Fondo principal */
  --secondary-bg: #1a1a2e;         /* Fondo secundario */
  --accent-color: #ffd700;         /* Color de acento */
  --text-color: #ffffff;           /* Color del texto */
  --score-color: #00ff88;          /* Color de puntuación */
  --wall-color: #4a90e2;           /* Color de muros */
  --pacman-yellow: #ffeb3b;        /* Color de Pac-Man */
  --ghost-red: #ff5252;            /* Color del fantasma rojo */
  --ghost-orange: #ff9800;         /* Color del fantasma naranja */
  --ghost-cyan: #00bcd4;           /* Color del fantasma cian */
}
```

### **Configuración del Juego**
Modifica las constantes en JavaScript:

```javascript
const rows = 15;                    // Número de filas del mapa
const cols = 15;                    // Número de columnas del mapa
const cellSize = canvas.width / cols; // Tamaño de cada celda

// Probabilidad de generación de muros (0.0 - 1.0)
map[y][x] = Math.random() < 0.3 ? 1 : 0;

// Velocidad de movimiento de fantasmas (en milisegundos)
setInterval(moveGhosts, 200);

// Duración de invencibilidad (en milisegundos)
setTimeout(() => { isInvincible = false; }, 5000);
```

### **Efectos Visuales**
Personaliza las animaciones CSS:

```css
/* Velocidad de partículas flotantes */
@keyframes float {
  0% { transform: translateY(100vh) rotate(0deg) scale(0); }
  100% { transform: translateY(-100px) rotate(360deg) scale(0); }
}

/* Efecto de brillo del título */
@keyframes titleGlow {
  from { text-shadow: 0 0 10px var(--accent-color); }
  to { text-shadow: 0 0 45px var(--accent-color); }
}
```

## 🔍 Troubleshooting

### **Problemas Comunes**

#### **El juego no se carga**
- Verifica que tu navegador soporte HTML5 Canvas
- Asegúrate de que JavaScript esté habilitado
- Intenta abrir la consola del navegador para ver errores

#### **Rendimiento lento**
- Cierra otras pestañas del navegador
- Verifica que no haya otros procesos pesados ejecutándose
- Considera reducir la frecuencia de movimiento de fantasmas

#### **Controles no responden**
- Verifica que la ventana del juego tenga el foco
- Asegúrate de que no haya otros elementos capturando los eventos de teclado
- Prueba hacer clic en el canvas antes de usar las teclas

#### **Mapa no se genera correctamente**
- El algoritmo BFS puede fallar con configuraciones muy restrictivas
- Reduce la probabilidad de generación de muros (cambia 0.3 por 0.2)
- Verifica que el tamaño del mapa sea razonable

### **Solución de Errores**

#### **Error: "Canvas is not supported"**
```javascript
// Verificar soporte de Canvas
if (!canvas.getContext) {
  alert('Tu navegador no soporta Canvas. Actualiza tu navegador.');
  return;
}
```

#### **Error: "requestAnimationFrame is not defined"**
```javascript
// Fallback para navegadores antiguos
const requestAnimationFrame = window.requestAnimationFrame ||
                             window.webkitRequestAnimationFrame ||
                             window.mozRequestAnimationFrame ||
                             function(callback) { setTimeout(callback, 1000/60); };
```

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! Para contribuir:

1. **Fork** el proyecto
2. Crea una **rama** para tu feature (`git checkout -b feature/AmazingFeature`)
3. **Commit** tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. **Push** a la rama (`git push origin feature/AmazingFeature`)
5. Abre un **Pull Request**

### **Áreas de Mejora Sugeridas**
- [ ] Añadir efectos de sonido
- [ ] Implementar múltiples niveles
- [ ] Añadir power-ups adicionales
- [ ] Mejorar la IA de los fantasmas
- [ ] Añadir modo multijugador
- [ ] Implementar sistema de vidas
- [ ] Añadir animaciones de Pac-Man
- [ ] Crear editor de mapas
- [ ] Añadir sistema de high scores
- [ ] Implementar modo oscuro/claro

## 👏 Créditos

### **Desarrollado por**
- **Miguel Angel** - Desarrollador principal
- **Contribuidores** - Lista de contribuidores

### **Inspirado en**
- **Pac-Man** - Namco (1980)
- **Clásicos de Arcade** - Era dorada de los videojuegos

### **Recursos Utilizados**
- **Fuentes**: Google Fonts (Orbitron, Press Start 2P)
- **Colores**: Paleta retro-futurista personalizada
- **Efectos**: CSS3 y Canvas 2D API nativos

### **Agradecimientos**
- Comunidad de desarrolladores web
- Entusiastas de los juegos retro
- Contribuidores de código abierto

---

## 📞 Contacto

- **GitHub**: [@Miguelang-c](https://github.com/Miguelang-c)
- **Proyecto**: [Pac-Man Mejorado](https://github.com/Miguelang-c/PACMAN---Mejora)

---

**⭐ Si te gusta este proyecto, ¡dale una estrella en GitHub!**

