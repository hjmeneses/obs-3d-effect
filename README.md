# 3D Effect 2

*A 3D rotation filter for OBS Studio, based on Exeldro's [3D Effect](https://github.com/exeldro/obs-3d-effect), that runs next to the original.*

Filtro para **OBS Studio** que gira y mueve una fuente en 3D. Parte del [3D Effect](https://github.com/exeldro/obs-3d-effect) de Exeldro (todo el crédito del filtro original es suyo) y agrega opciones para que la fuente no cambie de tamaño, no se corte al girar y se vea suave en ángulos fuertes. Tiene su propio id, así que **convive con el original**: puedes tener los dos instalados y tus escenas con 3D Effect siguen igual.

*[English below](#english)*

<img src="images/3d-effect-2.png" alt="La misma fuente girada con 3D Effect 2: en modo normal se recorta; con Dibujar directo se ve completa" width="600">

<sub>Mismos ajustes, con Conservar tamaño activo: a la izquierda el modo normal recorta lo que se sale del recuadro; a la derecha, Dibujar directo la muestra completa. / Same settings with Keep size on: normal mode clips what leaves the source bounds (left); Direct draw shows it whole (right).</sub>

## Descarga e instalación

Descarga el último [release](https://github.com/hjmeneses/obs-3d-effect/releases/latest) (compilado para OBS 33):

- **Windows:** con OBS cerrado, descomprime el `.zip` en `C:\ProgramData\obs-studio\plugins`.
- **Ubuntu:** `sudo apt install ./3d-effect-2-<versión>-x86_64-linux-gnu.deb`.
- **macOS:** instala el `.pkg` (compilado para macOS pero sin probar).

En una fuente: **Filtros → + → Efecto 3D 2** (en inglés, **3D Effect 2**).

## Qué agrega al 3D Effect

Todo está en el grupo **Opciones** del filtro y viene apagado, así que un filtro nuevo se comporta como el original hasta que lo cambies.

| Opción | Qué hace |
|---|---|
| Conservar tamaño y usar unidades reales | El campo de visión ya no cambia el tamaño de la fuente sin girar (como la perspectiva de CSS), y la posición X/Y/Z va en píxeles reales de la fuente, sin depender de la escala. |
| Margen | Espacio extra alrededor de la fuente, en % de su tamaño por lado, para que lo que gira hacia afuera no se corte. |
| Supersampling 2x | Dibuja al doble de resolución y reduce: orillas suaves y menos parpadeo en ángulos fuertes, a cambio de más GPU. |
| Ocultar la cara trasera | No dibuja la fuente cuando queda de espaldas a la cámara. |
| Filtrado de calidad (mipmaps y anisotrópico) | Dibuja la fuente plana y la gira como textura, muestreada con mipmaps y anisotrópico 16x: el texto y las líneas finas ya no parpadean de lejos ni en ángulos fuertes. Funciona también con Dibujar directo. |
| Dibujar directo (sin recorte) | Pinta la fuente con su perspectiva directamente en la escena, como BFX 3D Rotation: lo que gira hacia afuera se ve completo sin margen y sin textura intermedia. En este modo Margen y Supersampling no aplican. Debe ser el último filtro de la fuente, porque uno que venga después lo vuelve a recortar. |

Funciona con las transiciones de [Move](https://github.com/exeldro/obs-move-transition) igual que el original.

Para girarlo con el mouse arrastrando sobre la imagen de la fuente, usa [Shader Dock](https://github.com/hjmeneses/shader-dock).

## Compilar

Con la [plantilla oficial de plugins de OBS](https://github.com/obsproject/obs-plugintemplate): `cmake --preset windows-x64` y `cmake --build build_x64 --config RelWithDebInfo`. El código está en `src/`.

## Ramas

- `effect-2` (por defecto): 3D Effect 2.
- `improvements`: las primeras mejoras, todavía con el id del original (reemplazaba al 3D Effect en lugar de convivir con él). Ya no se actualiza.
- `master`: el original de Exeldro, sin cambios.

## Transparencia y uso de IA

Siguiendo las [directrices de recursos de OBS](https://obsproject.com/forum/resources/) y la [política de IA de OBS Studio](https://github.com/obsproject/obs-studio/blob/master/CONTRIBUTING.md#aimachine-learning-policy):

- **Asistencia de IA:** El filtro original es obra de Exeldro; las extensiones de este fork (Conservar tamaño, Margen, Supersampling 2x, Ocultar cara trasera, Filtrado de calidad, Dibujar directo, CI y documentación) se desarrollaron con apoyo de asistentes de programación de IA, bajo dirección, revisión y pruebas del autor.
- **Verificación y pruebas:** Compilado en CI para Windows, macOS y Ubuntu, y probado en vivo en OBS Studio 33 junto al 3D Effect original y [Shader Dock](https://github.com/hjmeneses/shader-dock) (paquete de macOS compilado pero sin probar en hardware).

---

## English

A filter for **OBS Studio** that rotates and moves a source in 3D. It starts from Exeldro's [3D Effect](https://github.com/exeldro/obs-3d-effect) (all credit for the original filter goes to Exeldro) and adds options so the source keeps its size, does not get clipped when it rotates, and looks smooth at steep angles. It has its own id, so it **runs next to the original**: you can keep both installed and your scenes with 3D Effect stay as they are.

### Download and install

Download the latest [release](https://github.com/hjmeneses/obs-3d-effect/releases/latest) (built for OBS 33):

- **Windows:** with OBS closed, unzip the `.zip` into `C:\ProgramData\obs-studio\plugins`.
- **Ubuntu:** `sudo apt install ./3d-effect-2-<version>-x86_64-linux-gnu.deb`.
- **macOS:** install the `.pkg` (built for macOS but untested).

On a source: **Filters → + → 3D Effect 2** (in Spanish, **Efecto 3D 2**).

### What it adds to 3D Effect

Everything is in the filter's **Options** group and starts off, so a new filter behaves like the original until you change it.

| Option | What it does |
|---|---|
| Keep size and use real units | The field of view no longer changes the size of the unrotated source (like CSS perspective), and Position X/Y/Z are real source pixels that do not depend on Scale. |
| Margin | Extra space around the source, as a percentage of its size on each side, so what rotates outward is not clipped. |
| Supersampling 2x | Renders at twice the resolution and scales down: smooth edges and less shimmering at steep angles, at the cost of more GPU. |
| Hide back face | Does not draw the source when it is turned away from the camera. |
| High quality filtering (mipmaps and anisotropic) | Draws the source flat and rotates it as a texture, sampled with mipmaps and 16x anisotropic filtering: text and fine lines no longer shimmer when far away or at steep angles. Also works with Draw directly. |
| Draw directly (no clipping) | Paints the source with its perspective straight into the scene, like BFX 3D Rotation: whatever rotates outward is fully visible, with no margin and no intermediate texture. In this mode Margin and Supersampling do not apply. It must be the last filter on the source, because a filter after it clips it again. |

It works with [Move](https://github.com/exeldro/obs-move-transition) transitions just like the original.

To rotate it with the mouse by dragging over the source image, use [Shader Dock](https://github.com/hjmeneses/shader-dock).

### Build

With the official [OBS plugin template](https://github.com/obsproject/obs-plugintemplate): `cmake --preset windows-x64` and `cmake --build build_x64 --config RelWithDebInfo`. The code is in `src/`.

### Branches

- `effect-2` (default): 3D Effect 2.
- `improvements`: the first changes, still under the original's id (it replaced 3D Effect instead of running next to it). No longer updated.
- `master`: Exeldro's original, unchanged.

### Development Transparency & AI Disclosure

In compliance with the [OBS Project Resource Guidelines](https://obsproject.com/forum/resources/) and the [OBS AI/Machine Learning Policy](https://github.com/obsproject/obs-studio/blob/master/CONTRIBUTING.md#aimachine-learning-policy):

- **AI Assistance:** The original filter is Exeldro's work; the fork additions (Keep size, Margin, Supersampling 2x, Hide back face, High quality filtering, Draw directly, CI, and documentation) were developed with the assistance of AI coding tools under the author's direction, review, and testing.
- **Verification & Testing:** Built in CI for Windows, macOS, and Ubuntu, and tested live in OBS Studio 33 alongside the original 3D Effect and [Shader Dock](https://github.com/hjmeneses/shader-dock) (macOS package built but untested on hardware).

## License

GPL-2.0, like the original.
