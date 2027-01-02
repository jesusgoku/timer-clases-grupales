Crea una **Progressive Web App (PWA)** de temporizador de intervalos para clases grupales, inspirada en la estética de alto contraste y números gigantes de *Timer Plus (VGFIT)*.

### 1. Arquitectura de Archivos (100% Offline y compatible con iOS)
Genera los 4 archivos necesarios para que funcione como una PWA instalable y 100% offline:
- `index.html`: Contiene toda la interfaz, estilos (Tailwind CSS CDN) y lógica en JavaScript.
- `manifest.json`: Configurado con `display: "standalone"`, `orientation: "any"`, colores negros (`#000000`) e ícono `icon.svg`.
- `sw.js`: Service Worker con estrategia *Cache-First* que almacene en caché los archivos locales y las librerías externas (Tailwind, Tone.js, Lucide Icons, Google Fonts) para uso sin internet.
- `icon.svg`: Ícono vectorial minimalista de cronómetro en fondo verde (`#16A34A`).
- Incluye meta etiquetas específicas para iOS (`apple-mobile-web-app-capable`, `apple-mobile-web-app-status-bar-style`, `apple-touch-icon`).

### 2. Estética Visual y Tipografía
- Fondo sólido de pantalla completa que cambia dinámicamente de color según la fase actual:
  - Listo / Completado: Gris oscuro (`#09090b`)
  - Calentamiento: Azul (`#2563EB`)
  - Trabajo: Verde brillante (`#16A34A`)
  - Descanso: Rojo intenso (`#DC2626`)
  - Descanso entre rondas: Naranja (`#EA580C`)
  - Enfriamiento: Cian (`#0891B2`)
- **Tipografía strictly monoespaciada**: Usa `JetBrains Mono` con `font-variant-numeric: tabular-nums` y `font-feature-settings: "tnum" 1` tanto en el reloj principal como en todos los contadores secundarios (**Serie/Rep**, **Ronda**, **Restante**) para que los dígitos nunca se muevan ni "salten" al cambiar.

### 3. Diseño Responsivo sin Scroll (100dvh + Safe Areas)
- La pantalla principal debe ocupar exactamente `100dvh` (con respaldo `100vh`), sin scroll y respetando `env(safe-area-inset-*)` para el notch y barras inferiores en iOS/Android.
- Tanto el reloj principal (`clamp()` combinando `vw` y `dvh`), como los botones de control inferiores y los contadores, deben escalar fluidamente para que **ningún elemento quede cortado** en ningún tamaño de pantalla.
- El botón de **pantalla completa** debe estar siempre visible (tanto en móvil como en escritorio).
- **Layout horizontal bajo (`@media (orientation: landscape) and (max-height: 520px)`):**
  - La **etiqueta de la fase actual** (ej. `CALENTAMIENTO`, `ENFRIAMIENTO`) se mantiene **siempre arriba del reloj** ocupando todo el ancho disponible para evitar desbordes laterales.
  - La **etiqueta de "Siguiente:"** pasa a ubicarse a la **derecha del reloj**, en dos líneas (`Siguiente:` arriba y el nombre de la fase abajo), con un `max-width: 30vw` y salto de línea para aprovechar mejor la altura reducida.

### 4. Funcionalidades del Temporizador y Gestión de Rutinas
- Configurar y guardar rutinas con nombre en `localStorage` (CRUD completo: crear, editar, eliminar y vista previa de duración total en tiempo real).
- Campos por rutina: Calentamiento, Trabajo, Descanso, Series por ronda, Rondas, Descanso entre rondas y Enfriamiento.
- Presets precargados: **Tabata Clásico (HIIT)**, **Funcional 40/20**, **GAP Quema & Tono**, **CrossFit EMOM 12'** y **Boxeo / Combat 3x1**.
- Controles inferiores: Reiniciar, Bloque anterior, Play/Pause, Siguiente bloque y Ajustes de sonido.
- Barra de progreso lineal de la fase actual, efecto de pulso en los últimos 3 segundos y soporte de `WakeLock` para que la pantalla no se apague durante la clase.

### 5. Feedback Sonoro (Tone.js)
- Síntesis de audio en tiempo real con `Tone.js` (sin archivos `.mp3` externos).
- Permite elegir estilo de alerta (**Pitido Digital**, **Campana de Boxeo** o **Silbato Agudo**).
- Permite configurar cuenta regresiva antes de terminar cada bloque (Desactivado, últimos 3s o últimos 5s), además de un botón para silenciar/activar rápido y otro para probar el sonido.