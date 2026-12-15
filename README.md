# Flores Amarillas

Dedicatoria animada: un ramo de girasoles dibujado en SVG florece bajo un cielo estrellado, con pétalos que caen y una tarjeta con un mensaje.

**Demo en vivo:** https://heatherfzst.github.io/Byron/

![Girasoles animados y tarjeta de mensaje](docs/captura.png)

## Qué hace

- Girasoles construidos con SVG, degradados y animaciones CSS.
- Estrellas generadas con JavaScript y pétalos que caen dibujados en `<canvas>`.
- Tarjeta de mensaje junto al ramo, pensada para cambiar el texto en `index.html`.

## Tecnologías

HTML, CSS, JavaScript sin frameworks, SVG y Canvas 2D.

## Cómo correrlo

Abre `index.html` en el navegador, o sirve la carpeta con:

```
python -m http.server 8000
```

## Estructura

```
index.html    Escena, SVG de las flores y tarjeta
styles.css    Estilos y animaciones
script.js     Estrellas y pétalos en canvas
```
