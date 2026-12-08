# Proyecto final · Visión por Computador I (curso 2026/2027)

**Localización de manzanas en el árbol para un robot de cosecha**

Autores: Alejandro López y Paulino Sanchiz.

El robot recibe una foto del árbol que tiene delante y debe devolver una máscara con los píxeles de manzana. El proyecto usa **solo técnicas clásicas de visión por computador vistas en la asignatura**: no hay redes neuronales, ni scikit-learn, ni scikit-image. Los clasificadores (KNN, SVM, árbol de decisión y Random Forest) y los descriptores HOG y LBP están implementados con NumPy.

Todo el trabajo está en un único notebook: `proyecto_final_manzanas.ipynb`.

## Contenido de la carpeta

| Elemento | Qué es |
|---|---|
| `proyecto_final_manzanas.ipynb` | Notebook con todo el código, las tablas, las figuras y las conclusiones |
| `dataset_manzanas/` | 100 fotos de train (`imagenes/`) con sus máscaras anotadas (`mascaras/`) |
| `dataset_test/` | 30 fotos de test del profesor con sus máscaras, con la misma estructura |
| `figuras/` | Las 31 figuras que genera el notebook, numeradas en el orden en que aparecen |
| `proyecto-VC1.pdf` | Enunciado del proyecto |
| `requirements.txt` | Dependencias de Python |

Las carpetas de datos no se suben al repositorio (están en `.gitignore`). Para ejecutar el notebook hay que colocarlas junto a él con esos nombres.

## Cómo ejecutarlo

```bash
python -m venv venv
venv\Scripts\activate          # Windows (en Linux/macOS: source venv/bin/activate)
pip install -r requirements.txt
jupyter notebook proyecto_final_manzanas.ipynb
```

Después, **Ejecutar todo**. Todas las semillas están fijadas, así que dos ejecuciones dan los mismos resultados. Entre versiones distintas de NumPy u OpenCV solo cambian ligeramente algunos clasificadores secundarios.

## Los dos sistemas

| | Entrada | Salida | Cómo funciona |
|---|---|---|---|
| **Pipeline 1 · Detección general** (`pipeline_general`) | Foto y técnica de segmentación | Máscara de fruta | Una técnica del temario y una limpieza morfológica común. Se comparan 27 técnicas. |
| **Pipeline 2 · Detección por color** (`pipeline_color`) | Foto, orden del robot (`verdes`, `rojas` o `ambas`) y, opcionalmente, el tipo de escena | Máscara de la fruta pedida | Etapa 1: señal amarilla (Lab b). Etapa 2: señal roja (Lab a) y asignación de color a cada región. Etapa 3: clasificador de regiones, solo si la validación lo justifica. |

## Técnicas del temario que se usan

| Tema | Técnicas |
|---|---|
| 2 | Espacios de color HSV y Lab |
| 3 | Filtros de mediana y gaussiano; morfología (apertura, cierre, dilatación, erosión) |
| 4 | Canny (dentro de Hough), histéresis y transformada de Hough |
| 5 | Otsu, Multi-Otsu, umbral iterativo, Yanni–Horne, P-tile, Niblack y Sauvola; crecimiento, división y unión de regiones; watershed; K-means, Fuzzy C-means, GMM con EM y Mean Shift |
| 6 | CLAHE, HOG, SIFT, LBP y MSER |
| 7 | Plantillas, KNN, palabras visuales, SVM (núcleos lineal, RBF, polinómico y sigmoide), árbol de decisión y Random Forest |

## Protocolo de evaluación

- **Train:** las 100 fotos de `dataset_manzanas/`. Todos los parámetros y modelos se eligen con validación cruzada de 5 pliegues. Cada pliegue reúne bloques de 10 fotos consecutivas, porque suelen mostrar el mismo árbol.
- **Test:** las 30 fotos de `dataset_test/`. Se evalúan una sola vez, con todo ya fijado.
- **Métricas:** Dice (principal), IoU, precisión, recall, F1 por objeto y error y sesgo del conteo, calculados por foto y promediados. Las diferencias se dan con intervalos bootstrap del 95 % y solo se consideran relevantes si superan 0.01 de Dice.

## Resultados principales (test, 30 fotos)

| Sistema | Dice |
|---|---|
| Pipeline 1 · Lab a o b (mejor técnica) | 0.463 |
| Pipeline 2 · Etapa 1 (solo señal amarilla) | 0.079 |
| **Pipeline 2 · final (señal amarilla y roja)** | **0.509** |

- El Pipeline 2 supera al Pipeline 1 en +0.046 [0.028, 0.065]. Además asigna un color a cada región, lo que le permite obedecer las órdenes `verdes` y `rojas`.
- La señal roja es lo que más aporta: de la Etapa 1 a la Etapa 2, el Dice sube +0.430.
- Ningún clasificador de regiones generaliza entre tipos de árbol: lo amarillo es fruta en un tipo de árbol y fondo en el otro, porque las manzanas de los árboles del fondo no están anotadas. Por eso el Pipeline 2 final no usa clasificador. Añadir el mejor (KNN) bajaría el Dice de test en −0.175.
- El test tiene dos grupos: el A (16 fotos, mismo tipo de árbol que las fotos mixtas de train) da 0.415, y el B (14 fotos, otra plantación con manzana roja oscura) da 0.616.
- Conocer el tipo de escena no es necesario: aporta +0.003 de Dice, una diferencia irrelevante.

## Mejoras probadas que no se adoptaron

La sección 6 del notebook prueba cinco ideas para mejorar el conteo y reducir los falsos positivos de manzanas reales no anotadas:

1. Separar frutos con watershed;
2. Filtrar regiones por tamaño;
3. Filtrar regiones por saturación;
4. Filtrar regiones por posición (franja inferior de la foto);
5. Contar por área típica o tras una erosión.

Ninguna supera el criterio de adopción en train. El filtro por posición parecía mejorar (+0.016), pero con validación cruzada anidada su efecto es +0.002 [−0.017, 0.023]: ayuda en las fotos mixtas y perjudica en las de solo verdes.

## Limitaciones

- Las máscaras no indican el color de cada manzana, así que las órdenes `verdes` y `rojas` solo se comprueban visualmente.
- Las máscaras solo marcan el árbol de delante: las manzanas de los árboles del fondo y las del suelo cuentan como error.
- Las etiquetas de escena (`solo_verdes`/`mixta`) de las fotos de train se han asignado de forma visual.
- El conteo es el punto más débil: varias manzanas cercanas se funden en una sola región.
