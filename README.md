# xbportal

Aplicación nativa en **Rust** todo-en-uno de **Xbox Remote Play** y **Xbox Cloud Gaming** para **Windows** (ROG Ally, Legion Go) y **AYN Thor (Android doble pantalla)**.

- 🌐 **Web oficial:** https://jcoronass.github.io/xbportal/
- ⬇️ **Windows (v2.5.0, ~3,9 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.0/xbportal-Setup-2.5.0.exe
- 🎮 **AYN Thor — Doble Pantalla (v2.5.0, ~5,6 MB):** https://github.com/jcoronass/xbportal/releases/download/v2.5.0/xbportal-android-2.5.0-dual.apk
- 🔄 **Auto-actualizable:** tanto la versión Windows (`.exe`) como la edición AYN Thor (`-dual.apk`) detectan, descargan con progreso en vivo e instalan automáticamente nuevas versiones desde GitHub Releases.

### Novedades AYN Thor (`v2.5.0`)
- **Doble pantalla nativa a 120 Hz:** juego limpio arriba (`1920×1080`) sin HUD ni overlays, y centro de mando táctil abajo (`1240×1080`) con **Rápido | Métricas | Ajustes | Red | Perfil** + botón **🌙** para apagar la pantalla inferior en negro puro OLED y encenderla al tocar.
- **Hardware Zero-Copy WebRTC (~19 ms decoder):** baja latencia nativa con `MediaCodec`, 60 FPS fluidos, vibración nativa Android y pestaña **Métricas** con gráfica en tiempo real de red y decoder.
- **Foco exclusivo del mando arriba:** la pantalla inferior es 100% táctil y sin scroll, el mando nunca navega en las dos pantallas a la vez y el **Probador de mando** se abre en pop-up en la pantalla superior.

> Este repositorio público aloja únicamente la web oficial y los lanzamientos compilados de **xbportal**.
