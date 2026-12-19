# 🎛️ Conversor de vídeos para creadores

Herramienta web, en un solo archivo, para preparar **tus propios vídeos** para redes sociales. Funciona entera en el navegador: **los archivos no se suben a ningún servidor**.

## Qué hace

| Función | Para qué |
|---|---|
| 🎵 **Sacar el audio** | Guarda el sonido de un vídeo en WAV, entero o solo un trozo (desde / hasta) |
| 📱 **Pasar a vertical** | Convierte un vídeo horizontal a 9:16 para Shorts, TikTok y Reels, con fondo desenfocado, negro o recortado al centro |
| 🗜️ **Comprimir** | Baja la resolución y el bitrate para que pese menos y se pueda enviar por WhatsApp o correo |

## Cómo usarlo

1. Abre `index.html` en Chrome o Edge (o usa la versión publicada en GitHub Pages).
2. Arrastra un vídeo MP4, WebM o MOV.
3. Elige qué quieres hacer y pulsa el botón.
4. Descarga el resultado.

> "Pasar a vertical" y "Comprimir" graban el vídeo en tiempo real: un vídeo de 1 minuto tarda 1 minuto. No cambies de pestaña mientras tanto.

## Tecnología

- HTML, CSS y JavaScript puros, sin dependencias.
- `AudioContext.decodeAudioData` para el audio y un codificador WAV propio.
- `<canvas>` + `captureStream` + `MediaRecorder` para el vídeo. Sale en MP4 si el navegador lo admite y, si no, en WebM.

## Uso responsable

Úsalo solo con vídeos que hayas hecho tú o que tengas permiso para usar. No sirve para descargar vídeos de YouTube ni de otras plataformas.

## Licencia

MIT
