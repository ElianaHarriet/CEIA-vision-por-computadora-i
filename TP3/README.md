# TP3 - Visión por Computadora I

## Consigna

Encontrar el logotipo de la gaseosa dentro de las imágenes provistas en
Material_TPs/TP3/images a partir del template Material_TPs/TP3/template

1. (4 puntos) Obtener una detección del logo en cada imagen sin falsos positivos
2. (4 puntos) Plantear y validar un algoritmo para múltiples detecciones en la imagen
coca_multi.png con el mismo témplate del ítem 1
3. (2 puntos) Generalizar el algoritmo del item 2 para todas las imágenes.

Visualizar los resultados con bounding boxes en cada imagen mostrando el nivel de confianza
de la detección.

## Material de Referencia

- Enlace al material del TP: `TP3_material` (crear symlink a `vision_computadora_I/Material_TPs/TP3` si aplica)
- Diapositivas Clase 4: `../vision_computadora_I/Diapositivas/Clase4.pdf`

### Crear el enlace simbólico (symlink)

Si aún no existe el enlace simbólico `TP3_material`, créalo desde la carpeta `TP3` con:

```bash
ln -s ../vision_computadora_I/Material_TPs/TP3 TP3_material
```

O desde la raíz del repositorio:

```bash
cd TP3
ln -s ../vision_computadora_I/Material_TPs/TP3 TP3_material
```