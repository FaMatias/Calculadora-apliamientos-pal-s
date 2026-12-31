# PALETIZA — Simulador 3D de paletización

Esto nació de repaletizar en supermercado: llegaba un palé con cajas mezcladas y había que rearmarlo por sección, uno para cocina, otro para salado, droguería, pescadería, charcutería, panadería. La primera versión solo decía cuántas cajas entraban por piso.

Ahora es un simulador 3D completo, con ese mismo cálculo como base del optimizador de capas:

- **Supermercado**: cajas de colores por sección, para repaletizar un palé mixto.
- **Centro logístico**: cinta transportadora y cross-dock de alta rotación.
- **Fábrica**: sacos deformables, con o sin paletizadora.
- **Paletizadora robot**: brazo articulado que trabaja capa a capa.

El optimizador prueba rejillas en ambas orientaciones y filas mixtas entrelazadas, espeja las capas para trabar el apilamiento y te dice unidades por capa y total, aprovechamiento de superficie, altura, peso y un índice de estabilidad, con avisos si te pasás de 1.000 kg o de 2 m.

Arrastrás para girar, pellizcás para zoom, desarmás el palé capa por capa. Sin registro y sin rastreadores: todo corre en tu navegador.

👉 https://famatias.github.io/Calculadora-apliamientos-pal-s/

## V2 — Repaletizar entre dos palés

Ahora hay dos palés, ORIGEN y DESTINO, y cajas de verdad: cada una con su tamaño, peso, sección y si es frágil. Tocás una caja y tocás el otro palé, la arrastrás, o pulsás MOVER. El inventario es editable: agregás cajas chicas, medianas, grandes, cubo, larga o mini, con el peso que quieras.

Y tiene consecuencias: estabilidad por palé, centro de gravedad visible como esfera, riesgo de vuelco, altura, peso, aprovechamiento de base y aplastamiento cuando ponés algo pesado sobre algo frágil o liviano — la caja se deforma y se inclina en 3D. Botones de auto-repaletizar por sección, pesado abajo y mezclar el origen para volver a empezar el desafío.
