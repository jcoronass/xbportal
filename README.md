# xbportal

Aplicación nativa en **Rust** todo-en-uno de **Xbox Remote Play** y **Xbox Cloud Gaming** para **Windows** (ROG Ally, Legion Go) y **AYN Thor (Android doble pantalla)**.

- 🌐 **Web oficial:** https://jcoronass.github.io/xbportal/
- ⬇️ **Windows (v2.5.0, ~3,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.0/xbportal-Setup-2.5.0.exe
- 📱 **Android — 1 Pantalla (v2.5.0, ~5,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.0/xbportal-android-2.5.0.apk
- 🎮 **AYN Thor — Doble Pantalla (v2.5.0, ~5,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.0/xbportal-android-2.5.0-dual.apk
- 🔄 **Auto-actualizable:** tanto Windows (`.exe`) como Android 1 pantalla (`.apk`) y AYN Thor (`-dual.apk`) detectan, descargan con progreso en vivo e instalan automáticamente nuevas versiones desde GitHub Releases.

### Novedades AYN Thor (`v2.5.0`)
- **Doble pantalla nativa a 120 Hz:** juego limpio arriba (`1920×1080`) sin HUD ni overlays, y centro de mando táctil abajo (`1240×1080`) con **Rápido | Métricas | Ajustes | Red | Perfil** + botón **🌙** para apagar la pantalla inferior en negro puro OLED y encenderla al tocar.
- **Motor Nativo `SurfaceView` + Qualcomm `MediaCodec` (~5–7 ms decoder):** vídeo y audio fuera de WebView con `KEY_LOW_LATENCY`, `AudioTrack` en modo FastMixer de baja latencia, 60 FPS estables a 1080p 1:1, **mando nativo a 250 Hz** (`KeyEvent`/`MotionEvent` directo con `TCP_NODELAY`) y vibración dual-motor Android. Incluye **Repetición instantánea (MP4)**, **Teclado rápido Xbox**, capturas PNG vía `PixelCopy` y pestaña **Métricas** con gráfica en tiempo real de red y decoder.
- **Foco exclusivo del mando arriba:** la pantalla inferior es 100% táctil y sin scroll, el mando nunca navega en las dos pantallas a la vez y el **Probador de mando** se abre en pop-up en la pantalla superior.

> Este repositorio público aloja únicamente la web oficial y los lanzamientos compilados de **xbportal**.
