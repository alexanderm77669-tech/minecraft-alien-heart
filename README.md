# 💚 Alien Heart — Minecraft Java 1.20.1

Proyecto de modelado 3D para **Minecraft Java Edition 1.20.1**, diseñado en **Blockbench**.
Basado en la referencia: un frasco de alquimia de vidrio con marco metálico gris, base de
madera oscura con placa dorada, corcho con sello verde, y un **corazón alienígena verde
brillante** que emite luz (modo nocturno/emisivo).

## Contenido

```
blockbench/
  alchemy_flask.bbmodel   # Bloque: estructura del frasco/laboratorio de alquimia
  alien_heart.bbmodel    # Entidad: corazón alienígena con animación de latido (heartbeat)
textures/
  glass.png              # Vidrio del frasco
  metal.png              # Marco metálico gris
  wood.png               # Base de madera oscura
  gold.png               # Placa y tuberías doradas
  cork.png               # Corcho superior
  wax.png                # Sello verde del corcho
  heart.png              # Textura emisiva del corazón alienígena
```

## Detalles del diseño

- **Bloque (`alchemy_flask`)**: base de madera con placa dorada, cámara de vidrio con marco
  metálico en las esquinas, cuello metálico, sello de cera verde y corcho. Incluye tubería dorada.
- **Entidad (`alien_heart`)**: corazón Alien de cubos verdes con hueso único `heart` y
  animación **`heartbeat`** en loop: pulso de escala tipo latido (lub-dub).
- Las texturas son **pixel art** de 16×16 y pueden editarse libremente en Blockbench.

## Cómo usarlo

1. Abre [blockbench.net](https://www.blockbench.net) o la app de **Blockbench 5.x** y carga cada `.bbmodel`.
   Los archivos usan el formato de proyecto 5.0 de Blockbench.
2. Las **texturas van incrustadas** dentro de cada `.bbmodel`, así que se cargan solas al abrirlo.
   Los PNG sueltos de `textures/` están disponibles por si quieres reemplazarlas o exportarlas.
3. En el corazón alienígena, las animaciones `heartbeat` e `idle_float` están en la pestaña de animación.
4. Exporta el modelo que necesites. Ten en cuenta que en **Java Edition** los modelos 3D
   personalizados requieren un mod que los cargue (un resource pack normal solo admite
   bloques/items con forma de cubo).
