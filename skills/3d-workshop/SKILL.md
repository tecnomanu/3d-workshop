---
name: 3d-workshop
description: Modelá piezas 3D con Sculta o planificá una reconstrucción visual con Hunyuan3D según medidas, forma y destino (STL, OBJ o GLB).
---
# Taller 3D

## Si tiene que encajar
Pedí escala, patrón de agujeros, holgura y pared mínima. No adivines medidas desde una foto. Copiá plate.sculta en una carpeta nueva con Node 18+ y npm. Ejecutá:

```bash
npm install --prefix . --save-exact --ignore-scripts --no-fund --no-audit sculta-3d@0.4.7
node_modules/.bin/sculta eval --unit mm --strict -o plate.stl plate.sculta
```

Esperá 40 × 20 × 4 mm, agujero pasante centrado Ø6 (cyl recibe radio), volumen ≈3087 mm³, WT=ok NM=0 B=0 y género 1. Extendé el cortador más allá de ambas caras. Ajustá la holgura en el corte, no escalando todo. Conservá fuente, lockfile y parámetros.

Para conjuntos nombrá cada sólido, mantené pivotes separados y usá `node_modules/.bin/sculta eval --scene -o parts.obj parts.sculta`. Revisá grupos y posición. Exportá un STL por pieza imprimible. Para animar consultá sculta-mascot-motion: Sculta no anima.

## Si importa la silueta
Para formas orgánicas podés usar una instalación autorizada de [Hunyuan3D](https://github.com/Tencent/Hunyuan3D-2). Esta skill no instala modelos. Comprobá licencia, memoria y compatibilidad antes de correrlos. Conservá el original; aislá un sujeto completo en RGBA, sin sombra, centrado y con margen. Revisá máscara y detalles finos. Registrá versión, semilla, parámetros e imagen. Generá una prueba a baja resolución y refiná el mismo latente si el modelo lo permite. Una textura frontal no resuelve la espalda. Si se fusionan partes, remodelalas; subir resolución no suele separarlas.

Para una solución mixta alineá referencias y reconstruí anclajes con medidas reales. Si faltan vistas, pedilas o explicitá qué inventaste.

## Entrega
Reimportá el archivo, verificá unidades (STL no las guarda), dimensiones, componentes, normales y volumen. Revisá frente, perfil y dorso. Para fabricación comprobá paredes, interferencias y capas en el laminador. Una malla cerrada no garantiza encaje. Entregá fuente y vista previa con STL para fabricar o GLB para visualizar, indicando qué verificaste.
