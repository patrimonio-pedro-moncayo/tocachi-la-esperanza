# Tocachi y La Esperanza, punto por punto

Página web para recorrer en 3D, desde el navegador, las nubes de puntos de dos iglesias patrimoniales del cantón Pedro Moncayo, en Pichincha (Ecuador):

- **Iglesia de Tocachi** (siglo XVI): exterior e interior.
- **Iglesia de La Esperanza** (1923): exterior.

Página publicada: https://patrimonio-pedro-moncayo.github.io/tocachi-la-esperanza/

## Qué se puede hacer

- Girar, acercarse y desplazarse por cada nube de puntos, en computadora o celular.
- Cambiar entre vista de puntos y vista sólida (malla generada a partir de la nube).
- Ver el color real, por altura o neutro.
- Medir distancias, ángulos y radios.
- Recortar la nube con una caja para ver secciones o el interior.

## Archivos

- `index.html`: la página completa (usa three.js desde jsDelivr).
- `data/`: nubes de puntos y mallas en versión web reducida. Cada `.png` guarda datos binarios en sus píxeles (coordenadas cuantizadas en 16 bits y color RGB); la página los decodifica al cargarlos. No son imágenes para ver.
- `img/`: fotografías de las iglesias.

Las nubes originales (E57) no están en este repositorio por su tamaño. La versión web es una versión reducida de esas nubes.
