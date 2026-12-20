# Segmentación de clientes de e-commerce con aprendizaje no supervisado

**Asignatura:** Base de Conocimiento, 7.º semestre
**Actividad:** Tarea complementaria, Aprendizaje No Supervisado
**Estudiante:** Angel D. Gadvay, Paralelo 1, código 7331
**Institución:** Escuela Superior Politécnica de Chimborazo (ESPOCH), Facultad de Informática y Electrónica, Ingeniería de Software

Este repositorio contiene el código de la actividad. El cuaderno `T2_Segmentacion_Clientes.ipynb` hace cuatro cosas, en este orden:

1. Genera un conjunto de datos sintético de 800 clientes de comercio electrónico.
2. Lo explora y lo prepara (valores atípicos, pair plot, estandarización).
3. Segmenta a los clientes con **K-Means** y busca clientes anómalos con **DBSCAN**.
4. Describe cada segmento con sus medias, un nombre y una estrategia de marketing.

Todo se ejecuta de principio a fin sin archivos externos y sin errores. El conjunto de datos no se descarga: se crea dentro del cuaderno con una semilla fija, así que cualquier persona obtiene exactamente los mismos resultados.

---

## Contenido del repositorio

```
T2_ANS/
├── README.md                              Esta explicación
├── requirements.txt                       Librerías necesarias
├── T2_Segmentacion_Clientes.ipynb         Cuaderno con todo el código y sus resultados
├── datos/
│   ├── clientes_ecommerce.csv             Dataset generado (800 clientes, 10 columnas)
│   └── clientes_ecommerce_segmentado.csv  Dataset con la columna cluster y la etiqueta de DBSCAN
└── figuras/                               Gráficos que produce el cuaderno (PNG)
    ├── pairplot.png
    ├── codo.png
    ├── silhouette.png
    ├── heatmap_centroides.png
    ├── clusters_pca.png
    ├── k_distancia.png
    └── dbscan_anomalias.png
```

Los archivos de `datos/` y `figuras/` son los que produjo la última ejecución del cuaderno. Si se vuelve a ejecutar, se generan de nuevo con el mismo contenido.

---

## Cómo usarlo

### Opción 1: en el computador

Se recomienda Python 3.10 o superior.

```bash
git clone https://github.com/chvya/T2_ANS.git
cd T2_ANS

python -m venv .venv
# Windows:  .venv\Scripts\activate
# Linux/macOS:  source .venv/bin/activate

pip install -r requirements.txt
jupyter lab T2_Segmentacion_Clientes.ipynb
```

Dentro de Jupyter se elige **Run → Run All Cells** (ejecutar todas las celdas). También funciona en VS Code: se abre el archivo `.ipynb`, se selecciona el entorno `.venv` como kernel y se pulsa **Run All**.

### Opción 2: ejecutar desde la terminal, sin abrir Jupyter

```bash
jupyter nbconvert --to notebook --execute --inplace T2_Segmentacion_Clientes.ipynb
```

Este comando ejecuta todas las celdas y guarda los resultados dentro del mismo cuaderno. Si termina sin mensajes de error, el código funciona.

### Opción 3: en Google Colab

1. Abrir [Google Colab](https://colab.research.google.com/) y elegir **Archivo → Abrir cuaderno → GitHub**.
2. Pegar la dirección `https://github.com/chvya/T2_ANS` y abrir `T2_Segmentacion_Clientes.ipynb`.
3. Elegir **Entorno de ejecución → Ejecutar todas**.

Colab ya trae las librerías necesarias. Las carpetas `datos/`, `figuras/` y `resultados/` se crean solas en el espacio temporal de Colab.

### Tiempo y versiones

- La ejecución completa dura alrededor de 15 segundos.
- Probado con Python 3.13 en dos entornos nuevos, ambos sin errores y con resultados idénticos:
  - versiones mínimas del archivo `requirements.txt`: numpy 2.0.2, pandas 2.2.3, scikit-learn 1.5.2, matplotlib 3.9.2 y seaborn 0.13.2;
  - versiones recientes instaladas con `pip install -r requirements.txt`: numpy 2.5, pandas 3.1, scikit-learn 1.10, matplotlib 3.11 y seaborn 0.13.
- Las rutas son relativas a la carpeta del cuaderno. Hay que abrir Jupyter desde esa carpeta (o abrir el cuaderno directamente) para que `datos/` y `figuras/` se creen en el lugar correcto.

### Archivos que se crean al ejecutar

Además de `datos/` y `figuras/`, el cuaderno crea:

- `datos/clientes_arquetipo_real.csv`: arquetipo con el que se generó cada cliente. Solo sirve para validar; no entra en ningún modelo.
- `datos/clientes_ecommerce_tratado.csv`: datos después de limitar los valores extremos.
- `resultados/`: tablas en CSV y `resultados.json` con las cifras principales (selección de k, PCA, DBSCAN, estabilidad, etc.).

---

## Qué hace cada sección del cuaderno

| Sección | Contenido | Resultado principal |
|---|---|---|
| 0. Configuración | Librerías, semilla (42), carpetas de salida y estilo de los gráficos | Resultados repetibles |
| 1. Creación del dataset | Nueve variables con los rangos exigidos, cinco arquetipos, ruido y 16 clientes anómalos | `clientes_ecommerce.csv` |
| 2. Análisis exploratorio | Calidad de datos, valores atípicos con IQR, pair plot y prueba de la necesidad de estandarizar | `pairplot.png` |
| 3. K-Means | Estandarización, codo y Silhouette de k = 2 a 12, elección de k, columna `cluster`, heatmap de centroides y PCA | `codo.png`, `silhouette.png`, `heatmap_centroides.png`, `clusters_pca.png` |
| 4. DBSCAN | Curva k-distancia, 15 combinaciones de `eps` y `min_samples`, mejor configuración en PCA con el ruido marcado y comparación con K-Means | `k_distancia.png`, `dbscan_anomalias.png` |
| 5. Caracterización | Medias por cluster, nombre de negocio justificado con estadísticas y estrategia de marketing | Tabla de segmentos |
| 6. Preguntas técnicas | Cálculos de apoyo: K-Means sin estandarizar frente a estandarizado, efecto numérico del `StandardScaler` y estabilidad de k | Tablas de la sección |
| 7. Resumen | Guarda el dataset segmentado y las cifras principales | `clientes_ecommerce_segmentado.csv` |

---

## El conjunto de datos

Cada fila es un cliente. `cliente_id` solo lo identifica (C0001 a C0800) y **no se usa en los modelos**. Las otras nueve columnas son las variables de modelado.

| Variable | Rango | Tipo |
|---|---|---|
| `frecuencia_compras_mes` | 0.5 a 20 | decimal |
| `ticket_promedio_usd` | 5 a 500 | decimal |
| `dias_desde_ultima_compra` | 1 a 365 | entero |
| `num_categorias_distintas` | 1 a 15 | entero |
| `porcentaje_compras_con_descuento` | 0 a 1 | decimal |
| `num_devoluciones_año` | 0 a 10 | entero |
| `horas_navegacion_semana` | 0.5 a 30 | decimal |
| `num_reviews_escritos` | 0 a 50 | entero |
| `tasa_abandono_carrito` | 0 a 1 | decimal |

El cuaderno comprueba con `assert` que hay al menos 400 registros, que `cliente_id` es único y que todas las variables respetan su rango.

### Arquetipos

Se diseñaron cinco arquetipos de cliente. Los valores de la tabla son el valor típico de cada variable en el diseño (la mediana o la media de la distribución con la que se muestrea).

| Arquetipo | Clientes | Frecuencia mensual | Ticket (USD) | Días sin comprar | Categorías | Descuento | Devoluciones | Navegación (h) | Reviews | Abandono |
|---|---|---|---|---|---|---|---|---|---|---|
| Leal premium | 136 | 7.0 | 230 | 25 | 9.5 | 0.10 | 1.0 | 11 | 22 | 0.20 |
| Cazador de ofertas | 192 | 2.5 | 28 | 55 | 5.5 | 0.78 | 2.5 | 10 | 4 | 0.60 |
| Ocasional inactivo | 192 | 0.9 | 55 | 210 | 2.5 | 0.30 | 0.8 | 2.5 | 1 | 0.45 |
| Frecuente económico | 160 | 11 | 22 | 12 | 7.0 | 0.40 | 1.2 | 6 | 9 | 0.30 |
| Navegador indeciso | 104 | 1.8 | 85 | 85 | 4.0 | 0.35 | 1.5 | 20 | 3 | 0.88 |

Cada variable se muestrea con una distribución acorde a su naturaleza:

| Variables | Distribución |
|---|---|
| frecuencia y ticket | lognormal (asimétrica a la derecha) |
| recencia y navegación | gamma (positiva y asimétrica) |
| categorías | normal redondeada |
| descuento y abandono | beta (valores entre 0 y 1) |
| devoluciones y reviews | Poisson (conteos) |

### Ruido y anomalías

Los arquetipos **no son perfectamente separables**, por dos motivos:

- Cada distribución ya tiene dispersión propia, y los perfiles se solapan.
- El 12 % de los clientes de cada arquetipo se desplaza entre 25 % y 60 % hacia el perfil de otro arquetipo elegido al azar.

Además se insertan **16 clientes anómalos** (2 %). Cada uno parte del perfil de un arquetipo y lleva 2 o 3 variables a un extremo de su rango, en sentido contrario a lo habitual de ese arquetipo. Sirven para comprobar qué detecta cada algoritmo.

---

## Método

### Valores atípicos
Se usa el criterio del rango intercuartílico (IQR): atípico fuera de `[Q1 − 1.5·IQR, Q3 + 1.5·IQR]` y extremo fuera de `[Q1 − 3·IQR, Q3 + 3·IQR]`. Los valores extremos no se eliminan: se limitan a la frontera de 3·IQR (capping), de modo que se conserva al cliente y su valor no arrastra los centroides ni la escala.

### Estandarización
Sin estandarizar, la desviación estándar va de 0.24 (abandono) a 89.0 (días sin comprar), una razón de 373 veces, y dos variables (recencia y ticket) aportan 99.14 % de la varianza total. Por eso se aplica `StandardScaler` (media 0 y desviación 1) antes de K-Means, DBSCAN y PCA.

### K-Means
- Inicialización `k-means++`, `n_init=10`, `random_state=42`.
- Se calculan la inercia (método del codo) y el coeficiente Silhouette para k de 2 a 12.
- El codo se ubica con un criterio numérico: la distancia máxima de la curva a la recta que une sus extremos.
- Se elige el k que respaldan **ambas métricas**.
- Los clusters se renumeran de mayor a menor ticket promedio, de modo que el cluster 0 siempre es el de mayor ticket.
- El heatmap muestra los centroides en la escala original (se deshace la estandarización con `inverse_transform`).

### PCA
Se proyectan las nueve variables estandarizadas a dos componentes. Solo se usa para visualizar; el clustering se hace con las nueve variables.

### DBSCAN
- `min_samples = 2 × número de variables = 18`, regla recomendada para datos con varias dimensiones (Schubert et al., 2017).
- `eps` se busca en el codo de la curva de distancia al 18.º vecino.
- Se prueban 15 combinaciones: `eps` en {1.6, 1.8, 2.0, 2.2, 2.4} y `min_samples` en {5, 10, 18}.
- Los puntos de ruido (etiqueta −1) se interpretan como clientes anómalos.

---

## Resultados que produce el cuaderno

### Elección de k

| k | Inercia | Reducción de la inercia | Silhouette |
|---|---|---|---|
| 3 | 4120.1 | 20.2 % | 0.288 |
| 4 | 3267.0 | 20.7 % | 0.316 |
| **5** | **2751.2** | **15.8 %** | **0.340** |
| 6 | 2571.1 | 6.5 % | 0.307 |
| 7 | 2455.8 | 4.5 % | 0.269 |

El codo está en k = 5 (mayor distancia a la recta entre extremos) y la reducción de la inercia cae de 15.8 % a 6.5 % al pasar a k = 6. El Silhouette también tiene su máximo en k = 5 (0.340). Por eso se elige **k = 5**, que coincide con los cinco arquetipos de diseño (índice de Rand ajustado contra los arquetipos: 0.878).

![Método del codo](figuras/codo.png)
![Silhouette](figuras/silhouette.png)

### PCA
Las dos primeras componentes explican 35.5 % y 19.2 % de la varianza, 54.6 % en total.

![Clusters en PCA](figuras/clusters_pca.png)

### DBSCAN
Con `eps = 2.2` y `min_samples = 18`, DBSCAN encuentra **un solo cluster de 785 clientes y 15 de ruido** (1.9 %). Esto es coherente con el diseño: los arquetipos se solapan y forman una nube continua de densidad parecida, así que DBSCAN no los separa, pero sí aísla a los clientes lejanos.

- Los 15 clientes de ruido están, en promedio, a 4.96 unidades de su centroide de K-Means, frente a 1.66 del resto, y aportan 13.7 % de la inercia con solo 1.9 % de los clientes.
- Detecta 14 de los 16 anómalos insertados, con 1 falsa alarma.
- K-Means asigna esos clientes a un cluster sin señalarlos como distintos (el índice de Rand ajustado entre ambos métodos es cercano a 0).

![DBSCAN en PCA](figuras/dbscan_anomalias.png)

### Segmentos

| Cluster | Nombre | Clientes | Rasgos que lo justifican |
|---|---|---|---|
| 0 | Cliente Leal Premium | 140 | Mayor ticket (233.86 USD), 21 reseñas, 9.1 categorías, 12 % de compras con descuento |
| 1 | Navegador Indeciso | 110 | Mayor navegación (18.9 h) y mayor abandono de carrito (0.82) con pocas compras |
| 2 | Cliente Inactivo en Riesgo | 187 | Mayor recencia (208.8 días) y menor frecuencia (1.3 compras al mes) |
| 3 | Cazador de Ofertas | 196 | Mayor uso de descuento (76 %), más devoluciones (2.8) y ticket bajo (42.61 USD) |
| 4 | Comprador Frecuente de Bajo Ticket | 167 | Mayor frecuencia (11.1 compras al mes) y menor ticket (29.47 USD) |

La tabla completa con la estrategia de marketing de cada segmento está en la sección 5.2 del cuaderno.

![Heatmap de centroides](figuras/heatmap_centroides.png)

---

## Reproducibilidad

- Una sola semilla (`SEMILLA = 42`) controla la generación de datos, K-Means, PCA y las submuestras de estabilidad.
- Las etiquetas de K-Means se renumeran con un criterio fijo (ticket promedio de mayor a menor), por lo que no cambian entre versiones de scikit-learn.
- `arquetipo_real` se conserva aparte y **nunca** se usa para entrenar; solo valida los resultados.

## Problemas frecuentes

| Mensaje o síntoma | Causa y solución |
|---|---|
| `ModuleNotFoundError` | Faltan librerías. Ejecutar `pip install -r requirements.txt` con el entorno activado. |
| El cuaderno no encuentra o no crea `datos/` | Jupyter se abrió desde otra carpeta. Abrir el cuaderno desde la carpeta del repositorio. |
| Los gráficos no aparecen en VS Code | Seleccionar el kernel del entorno `.venv` y volver a ejecutar. |

## Referencias principales

- Schubert, E., Sander, J., Ester, M., Kriegel, H.-P. y Xu, X., «DBSCAN revisited, revisited: Why and how you should (still) use DBSCAN», *ACM Trans. Database Syst.*, vol. 42, n.º 3, 2017.
- Pedregosa, F. et al., «Scikit-learn: Machine learning in Python», *J. Mach. Learn. Res.*, vol. 12, pp. 2825–2830, 2011.
