# Principio_IA

Notebooks de mi maestría en inteligencia artificial: lenguaje, visión, aprendizaje automático y redes neuronales. Incluye el código, no la investigación ni el análisis que lo acompañaban.

## Levantar el proyecto

### 1. Comprueba que tienes Python 3.11

Este proyecto solo funciona con **Python 3.11**. Mira qué versiones tienes:

```powershell
py -0
```

Si no aparece la 3.11, instálala. No hace falta quitar las otras versiones:

```powershell
winget install -e --id Python.Python.3.11
```

[Graphviz](https://graphviz.org/download/) instalado en el sistema (para dibujar árboles con `pydotplus`):

  ```powershell
  winget install Graphviz.Graphviz
  ```
  Después reinicia VS Code y comprueba con `dot -V`.

Si no tienes `winget`, descárgala de [python.org](https://www.python.org/downloads/release/python-3119/). Al terminar, **cierra la terminal y abre una nueva** para que la detecte.

### 2. Crea el entorno y ábrelo

Abre PowerShell en la carpeta del repositorio.

**La primera vez**, crea el entorno virtual e instala las librerías (son varios GB):

```powershell
py -3.11 -m venv .venv
Set-ExecutionPolicy -Scope Process RemoteSigned
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

**Cada vez que quieras usarlo**, activa el entorno y abre los notebooks:

```powershell
.\.venv\Scripts\Activate.ps1
jupyter lab
```

Sabes que está activo porque la terminal muestra `(.venv)` al inicio de la línea. Jupyter se abre en el navegador: elige un notebook y ejecútalo con **Run > Run All Cells**. Para cerrar, pulsa `Ctrl+C` en la terminal y escribe `deactivate`.

En VS Code, abre el notebook y elige el kernel `.venv`.

En Linux o macOS se crea con `python3.11 -m venv .venv` y se activa con `source .venv/bin/activate`.

### Si algo falla

| Mensaje | Qué hacer |
|:--|:--|
| `No suitable Python runtime found` | Falta Python 3.11: vuelve al paso 1 y abre una terminal nueva |
| `running scripts is disabled on this system` | Ejecuta `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned` y activa el entorno otra vez. Solo afecta a esa terminal |
| `metadata-generation-failed`, `Unknown compiler(s)` o `No matching distribution found for tensorflow` | El entorno se creó con otra versión de Python. Bórralo con `Remove-Item -Recurse -Force .venv` y repite el paso 2 |

Para saber con qué versión se creó el entorno, actívalo y ejecuta `python --version`. Debe mostrar `3.11`.

### Configurar las claves

Solo hace falta para el notebook 4.2 (IBM Watson). Crea tu `.env` la primera vez; si ya lo tienes, no repitas este paso porque se sobrescribe:

```powershell
Copy-Item .env.example .env
```

Abre `.env` y rellena los valores:

| Variable | Para qué sirve |
|:--|:--|
| `IBM_API_KEY` | API key de IBM Cloud |

El archivo `.env` está en `.gitignore`: no lo subas nunca.

### Comandos útiles

| Comando | Qué hace |
|:--|:--|
| `pip install -r requirements.txt` | Instala o actualiza las dependencias |
| `pip list` | Muestra lo instalado |
| `jupyter nbconvert --to notebook --execute --inplace "ruta/al/notebook.ipynb"` | Ejecuta un notebook completo y guarda los resultados |

### Antes de ejecutar

- **Datos de NLTK:** se descargan aparte con `python -m nltk.downloader popular brown movie_reviews reuters treebank`.
- **Archivos de datos:** todo lo que leen los notebooks está en `recursos`. Los archivos de datos y audio están vacíos: reemplázalos por los reales.
- **Cámara web:** la primera parte de 1.4 toma fotos con la cámara del equipo.
- **Graphviz:** 2.7 necesita el programa además de la librería: `winget install Graphviz.Graphviz`.

## Estructura de `recursos`

La carpeta `recursos` contiene los archivos que usan los notebooks. Algunas carpetas **no se incluyen en el repositorio** por su tamaño, así que hay que crearlas manualmente para poder ejecutar los proyectos que dependen de ellas.

recursos/
├── Aprendizaje_Profundo/   ⚠️ no incluida (pesada)
│   ├── InputFlores/        imágenes de entrada (flores borrosas)
│   ├── TargetFlores/       imágenes objetivo (mismas flores, nítidas)
│   ├── checkpoints/        pesos guardados durante el entrenamiento
│   └── outputFlores/       imágenes generadas por el modelo
├── Audios/                 audios usados en los ejemplos
├── Datasets/               ⚠️ no incluida (pesada)
│   └── prendas/            una carpeta por clase (20 en total)
│       ├── black_dress/
│       ├── blue_shoes/
│       └── ...             (imágenes .jpg/.png directamente dentro)
├── Datos/                  datos de apoyo
└── Img/                    imágenes de apoyo

### Cómo recrear las carpetas que faltan

- **`Datasets/prendas`:** crear una carpeta por clase con el nombre `color_prenda` (`black_dress`, `blue_pants`, `white_shoes`, etc.) y colocar dentro sus imágenes, sin subcarpetas y con nombres cortos. El nombre de la carpeta es la etiqueta de la clase.
- **`Aprendizaje_Profundo`:** las carpetas `InputFlores` y `TargetFlores` deben tener la misma cantidad de imágenes `.jpg` con los mismos nombres de archivo (mínimo 400 pares). El notebook de Pix2Pix incluye una celda que las genera automáticamente a partir de un dataset público de flores. `checkpoints` y `outputFlores` se crean solas al ejecutarla.

## Contenido

Cada notebook empieza con su explicación, los datos que usa y el resultado.

### 1. Lenguaje y visión

Análisis de texto y tratamiento de imágenes.

| Notebook | Qué hace | Resultado | Librerías |
|:--|:--|:--|:--|
| [1.1 Frecuencia de letras y palabras](<1.- Procesamiento de lenguaje/1.- Manejo de datos por letra.ipynb>) | Cuenta los caracteres y palabras más usados en las reseñas de `movie_reviews` | — | NLTK, pandas, Matplotlib |
| [1.2 Filtros de imagen](<1.- Procesamiento de lenguaje/2.- Manejo de imagenes.ipynb>) | Parches, filtros y operadores morfológicos sobre una imagen | — | OpenCV, SciPy, scikit-learn |
| [1.3 Alineación de imágenes con SIFT y RANSAC](<1.- Procesamiento de lenguaje/3.- Algoritmo de RANSAC.ipynb>) | Encuentra puntos en común entre una imagen y su copia girada 60° y calcula la transformación | — | OpenCV, SciPy |
| [1.4 Flujo óptico y difuminado de caras](<1.- Procesamiento de lenguaje/4.- Detector de caras y blur.ipynb>) | Sigue el movimiento en la cámara y difumina los rostros de una foto | 8 caras detectadas | OpenCV |
| [1.5 Operaciones básicas con imágenes](<1.- Procesamiento de lenguaje/5.- Opencv y matplotlib.ipynb>) | Canales de color, escala de grises, redimensionado, desplazamiento y rotación | — | OpenCV, Matplotlib |
| [1.6 Clasificación de vinos, BERT y GPT-2](<1.- Procesamiento de lenguaje/6.- Red neuronal Bert y GPT.ipynb>) | Clasifica vinos con Naive Bayes y un árbol de decisión, y prueba BERT y GPT-2 en español | — | scikit-learn, Transformers, Plotly |
| [1.7 Etiquetado gramatical con HMM](<1.- Procesamiento de lenguaje/7.- Hidden Markov Model Tagger.ipynb>) | Asigna la categoría gramatical a cada palabra con un modelo oculto de Markov | — | NLTK, pandas, Plotly |
| [1.8 Generación de flores con Pix2Pix](<1.- Procesamiento de lenguaje/8.- Arquitectura Pix2Pix.ipynb>) | Red generativa (GAN) que crea versiones más nítidas de fotos de flores | — | TensorFlow |
| [1.9 Polaridad de tweets y nube de palabras](<1.- Procesamiento de lenguaje/9.- palabras en imagenes.ipynb>) | Clasifica tweets en español por polaridad y dibuja una nube con sus palabras | 61,3 % con SVM | NLTK, scikit-learn, wordcloud |

### 2. Aprendizaje automático

Bases matemáticas, clasificación y agrupamiento.

| Notebook | Qué hace | Resultado | Librerías |
|:--|:--|:--|:--|
| [2.1 Ecuaciones lineales](<2.- Aprendizaje automatico/01.- Ecuaciones_lineales.ipynb>) | Resuelve sistemas con NumPy, Cramer, Jacobi, Gauss-Seidel y eliminación de Gauss | — | NumPy |
| [2.2 Vectores](<2.- Aprendizaje automatico/02.- Vectores .ipynb>) | Producto punto, longitud, ángulo y proyecciones en 2D y 3D | — | NumPy, Matplotlib |
| [2.3 Derivadas](<2.- Aprendizaje automatico/03.- Derivadas.ipynb>) | Primeras y segundas derivadas, también parciales | — | SymPy, pandas, Matplotlib |
| [2.4 Propagación inversa](<2.- Aprendizaje automatico/04.- propagación_inversa.ipynb>) | Red neuronal programada desde cero para clasificar Iris | 92 % | NumPy, scikit-learn |
| [2.5 Descenso del gradiente](<2.- Aprendizaje automatico/05.- Visualizacion_de_funciones.ipynb>) | Busca y dibuja el mínimo de una función de dos variables | mínimo en 4 pasos | NumPy, SymPy, Matplotlib |
| [2.6 Reducción de dimensión con LDA](<2.- Aprendizaje automatico/06.- Conjunto_Datos.ipynb>) | Reduce los datos de vinos a dos variables y dibuja los grupos | — | scikit-learn, Plotly, Matplotlib |
| [2.7 Supervivencia en el Titanic](<2.- Aprendizaje automatico/07.- Matriz_confusion.ipynb>) | Predice la supervivencia a partir de la edad y muestra la matriz de confusión | 72 % | scikit-learn, seaborn, pydotplus |
| [2.8 XGBoost y Naive Bayes](<2.- Aprendizaje automatico/08.- Matriz_corrosiva.ipynb>) | Clasifica la calidad de vinos con XGBoost y las flores Iris con Naive Bayes | 90 % en Iris | XGBoost, scikit-learn, seaborn |
| [2.9 Programación genética](<2.- Aprendizaje automatico/09.- Programacion genetica.ipynb>) | Resuelve el problema de la mochila con un algoritmo genético | valor de 3950 $ | NumPy |
| [2.10 Agrupamiento de Iris](<2.- Aprendizaje automatico/10.- Clasificacion y agrupacion.ipynb>) | Agrupa las flores con k-means y con agrupamiento jerárquico | — | scikit-learn, SciPy |
| [2.11 Separación de audio](<2.- Aprendizaje automatico/11.- Classificacion y agrupamiento de audio(pend).ipynb>) | Separa tres grabaciones en componentes independientes con FastICA *(en progreso)* | — | librosa, scikit-learn |
| [2.12 Reducción de peso de imágenes](<2.- Aprendizaje automatico/12.- reductor_de_imagenes.ipynb>) | Comprime una imagen con descomposición SVD y muestra una alternativa más simple con Pillow | — | NumPy, imageio, Pillow |
| [2.13 Ruta óptima](<2.- Aprendizaje automatico/13.- Ruta optima.ipynb>) | Genera 10 000 productos de almacén y los agrupa, como primer paso para planificar rutas | — | scikit-learn, SciPy, pandas |

### 3. Aprendizaje profundo

Redes neuronales, desde una sola neurona hasta un MLP.

| Notebook | Qué hace | Resultado | Librerías |
|:--|:--|:--|:--|
| [3.1 Neurona de McCulloch-Pitts](<3.- Aprendizaje profundo/1.- McCulloch-Pitts .Ipynb>) | Comprueba si unos pesos y un umbral reproducen la puerta lógica AND | — | NumPy |
| [3.2 Neurona simple](<3.- Aprendizaje profundo/2.- modelo de neurona simple.Ipynb>) | Compara las activaciones sigmoide y ReLU con Iris | — | NumPy, scikit-learn |
| [3.4 Perceptrón multicapa (MLP)](<3.- Aprendizaje profundo/4.- MLP.ipynb>) | Reconoce dígitos escritos a mano de MNIST | 97,55 % | scikit-learn |
| [3.6 Arquitectura de una red neuronal](<3.- Aprendizaje profundo/6.- Arquitectura redes neuronales.ipynb>) | Red con una capa oculta y sigmoide, programada desde cero | — | NumPy |

### 4. Inteligencia artificial

Proyectos con modelos ya entrenados y servicios en la nube.

| Notebook | Qué hace | Resultado | Librerías |
|:--|:--|:--|:--|
| [4.1 Clasificador de prendas](<4.- Inteligencia artificial/1.- Detector de objetos.ipynb>) | Reconoce 21 tipos de prenda y color a partir de MobileNetV2 | 85,6 % | TensorFlow, TensorFlow Hub, OpenCV |
| [4.2 Predicción de salarios con IBM Watson](<4.- Inteligencia artificial/2.- Ibm watson pipeline.ipynb>) | Recupera un experimento de AutoAI, compara sus modelos y publica el mejor | — | ibm-watson-machine-learning |

Los porcentajes son aciertos en datos que el modelo no vio al entrenar.

### Pendientes

- 2.11 Terminar la separación de audio.
- 2.13 Calcular la ruta más corta.
- 3.3 Modelo estocástico y Adam.
- 3.5 Dropout.
