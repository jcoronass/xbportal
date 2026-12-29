# xbportal

Aplicación nativa en **Rust** todo-en-uno de **Xbox Remote Play** y **Xbox Cloud Gaming** para **Windows** (ROG Ally, Legion Go), **Android (móviles y portátiles)** y **AYN Thor (doble pantalla)**.

- 🌐 **Web oficial:** https://jcoronass.github.io/xbportal/
- ⬇️ **Windows (v2.5.0, ~3,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.0/xbportal-Setup-2.5.0.exe
- 📱 **Android — 1 Pantalla (v2.5.0, ~5,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.0/xbportal-android-2.5.0.apk
- 🎮 **AYN Thor — Doble Pantalla (v2.5.0, ~5,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.0/xbportal-android-2.5.0-dual.apk
- 🔄 **Auto-actualizable:** tanto Windows (`.exe`) como Android 1 pantalla (`.apk`) y AYN Thor (`-dual.apk`) detectan, descargan con progreso en vivo e instalan automáticamente nuevas versiones desde GitHub Releases.

### Novedades Android & AYN Thor (`v2.5.0`)
- **Motor Nativo `SurfaceView` + Qualcomm `MediaCodec` (~2,1 ms decoder):** vídeo y audio fuera de WebView con parcheador SPS (`max_num_reorder_frames=0`), `KEY_LOW_LATENCY`, `AudioTrack` FastMixer, bloqueo **`WIFI_MODE_FULL_LOW_LATENCY`**, `android:appCategory="game"`, `120 Hz` en pantalla, **mando nativo a 250 Hz** (`KeyEvent`/`MotionEvent` directo con `TCP_NODELAY`) y vibración dual-motor.
- **Edición Android 1 Pantalla:** interfaz completa estilo Portal optimizada para móviles ultrapanorámicos, **mando táctil Xbox superpuesto (250 Hz)** activable desde el QAM con respuesta háptica, Menú Rápido compacto en 1 columna, HUD personalizable, Tour de bienvenida y botón táctil superior derecho.
- **Edición AYN Thor Doble Pantalla (`-dual.apk`):** juego 100% limpio arriba (`1920×1080`) sin HUD ni overlays, y centro de mando táctil abajo (`1240×1080`) sin scroll con **Rápido | Métricas en vivo | Ajustes | Red | Perfil**, botón **🌙** para apagar la pantalla inferior en negro puro OLED y foco exclusivo del mando arriba.

> Este repositorio público aloja únicamente la web oficial y los lanzamientos compilados de **xbportal**.
