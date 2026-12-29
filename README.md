<div align="center"> 

# KuroAnime

**Centro multimedia modular de anime para iOS**

![iOS 16+](https://img.shields.io/badge/iOS-16%2B-050507?logo=apple&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-AVKit-9D4EFF?logo=swift&logoColor=white)
![IPA sin firmar](https://img.shields.io/badge/IPA-sin%20firmar-22D3EE)

</div>

App nativa con estética *Dark OLED Glassmorphism*: catálogo con datos reales, fuentes instalables por módulos y reproductor propio.

## Funciones

**Interfaz**

- Negro puro, tarjetas de cristal y acentos violeta y cian.
- Portada con parallax, transiciones animadas hacia la ficha y esqueletos de carga.
- Barra flotante con Inicio, Explorar, Mi Lista y Ajustes.

**Catálogo**

- Tendencias, anime en emisión y populares.
- Búsqueda en tiempo real con filtros por género, año, formato y estado.
- Fichas con sinopsis, puntuación, tráiler, personajes y episodios.
- Favoritos, historial y «Continuar viendo», guardados solo en el dispositivo.

**Reproductor**

- Vídeo HLS (`.m3u8`) y MP4.
- Doble toque para saltar 10 s y botón para saltar la intro (+85 s).
- Velocidad de 0.5x a 2x y selector de calidad y servidor.
- Picture-in-Picture y AirPlay.
- Subtítulos integrados o desde Archivos (`.srt` y `.vtt`), con tamaño y sincronización ajustables.

## Compilar el IPA

No necesitas Mac ni certificado de pago.

1. Abre la pestaña **Actions** de este repositorio.
2. Elige **Compilar IPA sin firmar** y pulsa **Run workflow**. También se ejecuta solo con cada cambio.
3. Al terminar, descarga `KuroAnime-unsigned.ipa` en la sección de artefactos.

## Instalar

Firma e instala el IPA con [SideStore](https://sidestore.io), [AltStore](https://altstore.io) o [Sideloadly](https://sideloadly.io). Con un Apple ID gratuito hay que renovarlo cada 7 días.

## Módulos

En **Ajustes** puedes importar un repositorio JSON por URL `https` o desde Archivos.

```json
{
  "name": "Mi repositorio",
  "modules": [
    {
      "id": "mi.catalogo",
      "name": "Mi catálogo",
      "languages": ["latino"],
      "type": "static",
      "catalog": [
        {
          "title": "Nombre del anime",
          "episodes": [
            { "number": 1, "streams": [{ "url": "https://ejemplo.com/ep1.m3u8" }] }
          ]
        }
      ]
    }
  ]
}
```

| Campo | Valores |
|---|---|
| `languages` | `latino`, `castellano`, `vose`, `english`, `japanese` |
| `type` | `static` (catálogo fijo), `json` (API) o `html` (expresiones regulares) |

<details>
<summary>Conectar una API (<code>type: json</code>) o una página (<code>type: html</code>)</summary>

```json
{
  "id": "mi.api",
  "name": "Mi API",
  "languages": ["vose"],
  "type": "json",
  "config": {
    "searchURL": "https://media.ejemplo.com/search?q={query}",
    "episodesURL": "https://media.ejemplo.com/anime/{animeId}/episodes",
    "streamsURL": "https://media.ejemplo.com/episodes/{episodeId}/streams",
    "searchList": "data",
    "episodeList": "data",
    "streamList": "data"
  }
}
```

Con `html`, sustituye las listas por `searchPattern`, `episodePattern` y `streamPattern`, usando grupos con nombre: `(?<id>…)`, `(?<title>…)`, `(?<number>…)` y `(?<url>…)`.

</details>

## Tecnología

SwiftUI, AVKit y AVFoundation. El proyecto de Xcode se genera con XcodeGen.

<details>
<summary>Estructura del proyecto (dentro de <code>KuroAnime.zip</code>)</summary>

```
├── project.yml
├── ejemplos/
└── KuroAnime/
    ├── App/          Arranque y navegación
    ├── Design/       Tema y componentes
    ├── Models/       Datos
    ├── Networking/   AniList y respaldo
    ├── Modules/      Sistema de fuentes
    ├── Persistence/  Historial y favoritos
    ├── Player/       Reproductor y subtítulos
    ├── Features/     Pantallas
    └── Resources/    Icono y recursos
```

</details>

## Datos

Los metadatos vienen de [AniList](https://anilist.co). El respaldo es [Tenrai](https://tenrai.org), compatible con Jikan v4 y con datos de MyAnimeList.

## Limitaciones

- Las sinopsis se muestran en inglés.
- Los subtítulos cargados como archivo no aparecen en PiP ni en AirPlay.

## Aviso

KuroAnime no aloja ni distribuye anime. Las dos fuentes incluidas reproducen vídeos de prueba. Añade solo módulos con contenido que tengas derecho a reproducir. Este proyecto no está afiliado a AniList, MyAnimeList ni Tenrai.
