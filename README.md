# xbportal

Aplicación nativa en **Rust** todo-en-uno de **Xbox Remote Play** y **Xbox Cloud Gaming** para **Windows** (ROG Ally, Legion Go), **Android (móviles y portátiles)** y **AYN Thor (doble pantalla)**.

- 🌐 **Web oficial:** https://jcoronass.github.io/xbportal/
- ⬇️ **Windows (v2.5.1, ~3,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.1/xbportal-Setup-2.5.1.exe
- 📱 **Android — 1 Pantalla (v2.5.1, ~5,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.1/xbportal-android-2.5.1.apk
- 🎮 **AYN Thor — Doble Pantalla (v2.5.1, ~5,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.1/xbportal-android-2.5.1-dual.apk
- 🔄 **Auto-actualizable:** tanto Windows (`.exe`) como Android 1 pantalla (`.apk`) y AYN Thor (`-dual.apk`) detectan, descargan con progreso en vivo e instalan automáticamente nuevas versiones desde GitHub Releases.

### Novedades `v2.5.1` (Windows, Android y AYN Thor)
- **Animaciones de consola rediseñadas:** cambio de tarjetas en Inicio con perspectiva 3D suave, onda luminosa de encaje, títulos direccionales y paralaje ambiental; entrada cinematográfica al stream (impulso del orbe + destello esmeralda + asentamiento de cámara); salida fluida con velo portal y regreso escalonado de los orbes sin cortes negros.
- **Motor Nativo Android `SurfaceView` + Qualcomm `MediaCodec` (~2,1 ms decoder):** parcheador SPS (`max_num_reorder_frames=0`), `KEY_LOW_LATENCY`, `AudioTrack` FastMixer, bloqueo **`WIFI_MODE_FULL_LOW_LATENCY`**, `android:appCategory="game"`, `120 Hz`, **mando nativo a 250 Hz** y soporte completo de borde a borde en pantallas con notch.
- **Edición Android 1 Pantalla:** **mando táctil Xbox superpuesto (250 Hz)** activable desde el Menú Rápido compacto en 1 columna con respuesta háptica, HUD personalizable, Tour de bienvenida y botón táctil superior derecho.
- **Edición AYN Thor Doble Pantalla (`-dual.apk`):** juego 100% limpio arriba (`1920×1080`) sin HUD ni overlays, y centro de mando táctil abajo (`1240×1080`) sin scroll con **Rápido | Métricas en vivo | Ajustes | Red | Perfil**, botón **🌙** OLED y foco exclusivo del mando arriba.

> Este repositorio público aloja únicamente la web oficial y los lanzamientos compilados de **xbportal**.
