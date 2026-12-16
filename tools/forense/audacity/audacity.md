---
title: "audacity"
tags: [forense, audio, espectrograma]
---

# Audacity

Editor de audio con interfaz gráfica. En CTF sirve para ver el **espectrograma** de un audio y descubrir tonos ocultos (DTMF, morse, frecuencias fijas).

## Uso básico

1. Abrir Audacity y arrastrar el archivo (`.wav`, `.mp3`, `.ogg`).
2. En la pista, abrir el menú (flecha junto al nombre) y elegir **Spectrogram**.
3. Ajustar el rango de frecuencias en las preferencias de la pista si hace falta.
4. Para acercarse: seleccionar un tramo y usar **View → Zoom In**.

## Qué mirar

| Lo que ves | Puede ser |
|---|---|
| Bandas horizontales fijas y repetidas (700–1500 Hz) | DTMF (teclado telefónico) |
| Puntos y rayas en dos tonos | Morse |
| Dibujo o texto en el espectrograma | Esteganografía visual |
| Tono único que sube o baja | Señal de módem / SSTV |

## Alternativa por terminal

```bash
sox audio.wav -n spectrogram -o espectrograma.png
```

## Lección

> Si un audio no dice nada al oído, mira el espectrograma. Los tonos ocultos se ven como dibujos o bandas.
