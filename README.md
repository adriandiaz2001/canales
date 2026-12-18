# Canales: publicador de vídeos

Este repositorio es la parte pública de dos canales *faceless* (sin presentador en cámara) de vídeos cortos para YouTube, Instagram y TikTok:

- **Error 404: Neuronas**: curiosidades y humor de oficina en 3D low-poly.
- **Leyendas Pixeladas**: videojuegos. Lore, «¿Y si…?», «Encuentra al impostor» y otros minijuegos, además de vídeos largos en 2D.

Los vídeos se programan en código con [Remotion](https://www.remotion.dev/), con voz generada con IA y subtítulos. Todos se publican etiquetados como contenido generado con IA.

## Qué hay aquí

| Carpeta | Para qué sirve |
|---|---|
| `publicador/*.py` | El **publicador**: lee una cola de vídeos aprobados y los sube a su hora a YouTube (Data API) e Instagram (Graph API). TikTok se sube a mano. |
| `publicador/web/` | La **web pública** que sirve GitHub Pages: la portada, la política de privacidad y los términos que piden las apps de Google, Meta y TikTok. |
| `publicador/web/videos/` y `portadas/` | Alojamiento **temporal** de cada vídeo y su portada. Instagram solo publica desde una URL pública, así que el vídeo se sube aquí justo antes y se borra después. |

Web: <https://adriandiaz2001.github.io/canales/publicador/web/>

## Cómo funciona

1. Cada vídeo terminado entra en la cola con su fecha y sus textos. Solo se publica si está marcado como aprobado.
2. Una tarea programada de Windows lanza `python -m publicador.publicar` cada hora y publica lo que toca.
3. Para Instagram, `subir_web.py` sube antes el vídeo y la portada a este repositorio.

Las claves y los tokens **no están en el repositorio**: se guardan solo en el equipo que publica.

## Uso

```
python -m publicador.publicar --seco     # qué publicaría, sin publicar
python -m publicador.publicar --estado   # lista la cola
python -m publicador.publicar            # publica lo que toca
```

La configuración inicial de las APIs está explicada en [`publicador/CONFIGURAR.md`](publicador/CONFIGURAR.md).
