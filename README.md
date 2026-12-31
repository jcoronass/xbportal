# xbportal

Aplicación nativa en **Rust** todo-en-uno de **Xbox Remote Play** y **Xbox Cloud Gaming** para **Windows** (ROG Ally, Legion Go), **Android (móviles y portátiles)** y **AYN Thor (doble pantalla)**.

- 🌐 **Web oficial:** https://jcoronass.github.io/xbportal/
- ⬇️ **Windows (v2.5.5, ~3,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.5/xbportal-Setup-2.5.5.exe
- 📱 **Android — 1 Pantalla (v2.5.5, ~5,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.5/xbportal-android-2.5.5.apk
- 🎮 **AYN Thor — Doble Pantalla (v2.5.5, ~5,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.5/xbportal-android-2.5.5-dual.apk
- 🔄 **Auto-actualizable:** tanto Windows (`.exe`) como Android 1 pantalla (`.apk`) y AYN Thor (`-dual.apk`) detectan, descargan con progreso en vivo e instalan automáticamente nuevas versiones desde GitHub Releases.

### Novedades `v2.5.5` (Windows, Android y AYN Thor)
- **Transiciones limpias sin texto fantasma (todas las versiones):** ajustes LB/RB, menú rápido sobre partida, selector de orbes y vuelta de secciones ahora animan una sola capa sin superponer textos.
- **Avisos flotantes arriba y `< 2 s`:** reubicados en la parte superior sin tapar controles, pie de ajustes ni portadas.
- **Pings suaves con media móvil y gráfica de red completa:** cada indicador especifica qué mide (Router, Xbox, Sesión), y la gráfica ocupa el 100% del ancho con escala visible en ms y leyenda de colores (**Router · Xbox · Internet**).
- **100% español y cabecera Cloud sincronizada:** estados de conexión (`Preparando sesión...`), textos propios por plataforma y categorías de Xbox Cloud traducidas; título y contador actualizados según el filtro activo (`Mis juegos comprados`, género, favoritos o búsqueda).
- **Editor de mando táctil (Android 1 pantalla):** nueva opción en *Ajustes → Audio y Mando* para arrastrar cada botón donde quieras y ajustar la opacidad (`20%–100%`) en vivo.
- **Gesto táctil horizontal en Inicio (Android):** corregida la actualización automática de assets UI (`BuildConfig.VERSION_NAME/CODE`) y reforzado el swipe horizontal en el carrusel de orbes.
- **WLAN Streaming Mode + Frame Pacing «Suave» + Anti-pixelación H.264:** mantiene todas las mejoras de baja latencia y calidad de imagen.
- **Shader GPU Cinema v2 (Windows):** Deband de doble radio tipo `mpv`/`madVR` activado en *Suave* por defecto en `Auto` y `Máxima calidad`, Auto-HDR con anclaje de negros profundos, Croma 4:4:4 bilateral 3×3 puro y dithering triangular 10-bit.
- **Ayuda contextual en vivo + etiquetas unificadas:** barra explicativa en Ajustes y píldora flotante en el QAM al situarte sobre cualquier opción; corregido el bitrate en caliente al alternar perfiles (`Auto`, `Baja latencia`, `Máxima calidad`, `Personalizado`).
- **Tour dedicado AYN Thor Doble Pantalla:** pasos adaptados a doble pantalla y apertura limpia en la pantalla superior para Tour y Novedades.
- **Animaciones de consola rediseñadas:** cambio de tarjetas en Inicio con perspectiva 3D suave, onda luminosa de encaje, títulos direccionales y paralaje ambiental; entrada cinematográfica al stream (impulso del orbe + destello esmeralda + asentamiento de cámara); salida fluida con velo portal y regreso escalonado de los orbes sin cortes negros.
- **Motor Nativo Android `SurfaceView` + Qualcomm `MediaCodec` (~2,1 ms decoder):** parcheador SPS (`max_num_reorder_frames=0`), `KEY_LOW_LATENCY`, `AudioTrack` FastMixer, bloqueo **`WIFI_MODE_FULL_LOW_LATENCY`**, `android:appCategory="game"`, `120 Hz`, **mando nativo a 250 Hz** y soporte completo de borde a borde en pantallas con notch.
- **Edición Android 1 Pantalla:** **mando táctil Xbox superpuesto (250 Hz)** activable desde el Menú Rápido compacto en 1 columna con respuesta háptica, HUD personalizable, Tour de bienvenida y botón táctil superior derecho.
- **Edición AYN Thor Doble Pantalla (`-dual.apk`):** juego 100% limpio arriba (`1920×1080`) sin HUD ni overlays, y centro de mando táctil abajo (`1240×1080`) sin scroll con **Rápido | Métricas en vivo | Ajustes | Red | Perfil**, botón **🌙** OLED y foco exclusivo del mando arriba.

> Este repositorio público aloja únicamente la web oficial y los lanzamientos compilados de **xbportal**.
