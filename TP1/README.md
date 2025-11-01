# TP1 - Visión por Computadora I

## Consigna

### Parte 1: Algoritmo White Patch
Imágenes disponibles en: `TP1_material/white_patch/`

1. Implementar el algoritmo White Patch para librarnos de las diferencias de color de iluminación.
2. Mostrar los resultados obtenidos y analizar las posibles fallas (si es que las hay) en el caso de White patch.

### Parte 2: Histogramas
Imágenes: `img1_tp.png` y `img2_tp.png`

1. Leer las imágenes con OpenCV en escala de grises y visualizarlas.
2. Elegir el número de bins conveniente y graficar su histograma, comparar los histogramas entre sí.
3. Explicar lo que se observa. Si tuviera que entrenar un modelo de clasificación/detección de imágenes, ¿considera que puede ser de utilidad tomar como 'features' a los histogramas?

## Material de Referencia

- Enlace al material del TP: [TP1_material](TP1_material)
- Diapositivas Clase 2: `../vision_computadora_I/Diapositivas/Clase2.pdf`

### Crear el enlace simbólico (symlink)

Si no está hecho el enlace simbólico `TP1_material`, se puede crear con el siguiente comando desde la carpeta `TP1`:

```bash
ln -s ../vision_computadora_I/Material_TPs/TP1 TP1_material
```

O desde la raíz del repositorio:

```bash
cd TP1
ln -s ../vision_computadora_I/Material_TPs/TP1 TP1_material
```
