# VTD - Test Data Science - Clasificación

Este [repositorio](https://github.com/victosdur/VTD-TestDataScience-Clasificacion.git) contiene los datos y experimentos realizados referente a un ejemplo práctico, el cuál tiene como objetivo aplicar técnicas de data science e inteligencia artificial a un conjunto de datos de clasificación, es decir, predecir la clase a la que pertenecen los datos (ejemplo: correo spam vs no spam).

## Uso

1. Clonar este repositorio/carpeta:

```
git clone https://github.com/victosdur/VTD-TestDataScience-Clasificacion.git 
```

2. Crear un entorno virtual (en concreto este proyecto se ha desarrollado usando Python3.10.11). Particularmente, me gusta crear un entorno virtual para proyecto que voy a llevar a cabo, para no mezclar dependencias que puedan ser requeridas en otros proyectos. Para ello suelo proceder con la herramienta virtualenv de Python. De la misma manera, por agilizar la creación y activación de los entornos, suele denominarlos por `env`.

```
virtualenv -p python env # pip install virtualenv - instalarlo si no lo tienes instalado virtualenv en Python base
```

3. Activar el entorno virtual:

```
env\Scripts\activate
```

4. Instalar las dependencias necesarias:

```
pip install requeriments.txt
```


## Estructura del repositorio

- `data\`: Contiene los datos usados en la experimentación.

- `results\`: Contiene los resultados en formato csv para cada método de IA.

- `figures\`: Contiene las imágenes generadas durante el EDA y la experimentación.

- `requeriments.txt`: Contiene todas las dependencias del proyecto.

- `utils`: Contiene algunas funcionalidades usadas en los notebooks.

- `notebooks\`: Contiene los diferentes notebooks llevados a cabo en el proyecto: `EDA.ipynb` hace referencia al análisis exploratorio, incluyendo la carga, limpieza, y transformación de los datos, así como ciertas visualizaciones de los datos, con el objetivo de tener un primer conocimiento de los mismos; `EleccionModelo.ipynb` hace referencia al testeo de varios modelos de IA, con el objetivo de comprobar cuál parece tener mejor un rendimiento de entre las posibles elecciones; `ResultadosModeloFinal.ipynb` hace referencia al estudio exhaustivo del rendimiento del modelo elegido como definitivo en referencia al conjunto de datos de test, incluyendo una "reproducción" en local del uso del modelo para producir la respuesta sobre una nueva muestra. Quizás este último aspecto consideraís más oportuno hacerlo de otra manera, pero como comenté en la entrevista previa, no me he encargado de dicha tarea previamente, a excepción de testeos en local.

- `outputs\`: Contiene los outputs de los notebooks en formato html, incluyendo el código y la salida de los mismos.

## Uso particular en VScode (usado habitualmente por mi parte como entorno de desarrollo).

Para poder seleccionar y ejecutar como `kernel` el referente al entorno creado en vscode, instalar ipykernel.

```
pip install ipykernel #incluido een el requeriments
```

Para obtener el pdf/html de los notebooks desarrollados hay que instalar y usar la herramienta nbconvert:

```
pip install jupyter nbconvert # instalación, jupyter necesario para poder ejecutar el siguiente comando
jupyter nbconvert --to html --execute notebook.ipynb --output notebook.html # incluye código y salidas
```
