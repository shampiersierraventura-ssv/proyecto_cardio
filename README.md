# Pipeline de Análisis — Heart Disease Dataset
Análisis exploratorio del dataset cardiovascular de la UCI.
El pipeline carga, limpia y analiza 303 registros clínicos
para explorar patrones asociados a enfermedades cardíacas.
## Autor
Shampier Moises Sierra Ventura
Instituto de Analítica y Negocios — Lima, Perú
Curso 1: Git & GitHub para Data Science
## Instalación
pip install ucimlrepo pandas matplotlib seaborn
## Ejecución
Abrir y ejecutar el notebook main.ipynb en orden.
## Estructura del proyecto
data/ Datos generados por el notebook (ignorados por Git)
outputs/ Figuras y resúmenes generados (ignorados por Git)
main.ipynb Notebook principal del pipeline
README.md Descripción del proyecto
.gitignore Archivos excluidos del control de versiones
## Historial de la Fase 1
4000f54 (HEAD -> main) feat: analisis exploratorio con tres visualizaciones
8c7b5a4 feat: limpieza de valores invalidos y duplicados
cfe9675 feat: inspeccion inicial del dataset
729e1fd feat: cargar dataset cardiovascular desde UCI
d8f7eb8 chore: agregar notebook principal del pipeline
0a11a2c chore: inicializar estructura del proyecto
## Resultado clave
El 45.9% de los pacientes del dataset presenta enfermedad cardíaca.
## Decisiones del historial
En la Fase 2 se usó ‘git reset HEAD~1‘ para deshacer un commit
cuyo mensaje no era descriptivo ("cambios"). Los archivos
modificados se conservaron y se volvieron a commitear con
un mensaje que explica claramente qué cambió y por qué.
Esta práctica es útil antes de hacer push al remoto, cuando
aún es posible reescribir el historial local sin afectar
a otros colaboradores.
- Rama visualizaciones: boxplot de colesterol agregado.
- Rama estadisticas: resumen por grupo de edad agregado.
## Historial final del proyecto
*   43ac968 (HEAD -> main) merge: integrar visualizaciones y estadisticas en main
|\  
| * 5d5cce6 (feature/estadisticas) docs: registrar cambio en README rama estadisticas
| * 7b6a175 feat: agregar resumen estadistico por grupo de edad
* | 5298781 (feature/visualizaciones) docs: registrar cambio en README rama visualizaciones
* | 5d108f8 feat: agregar boxplot de colesterol por condicion
|/  
* f938882 docs: documentar correccion de historial en README
* 39ea1a2 docs: agregar resultado clave del EDA en README
* fea8a3f docs: registrar historial de fase 1 en README
* 4000f54 feat: analisis exploratorio con tres visualizaciones
* 8c7b5a4 feat: limpieza de valores invalidos y duplicados
* cfe9675 feat: inspeccion inicial del dataset
* 729e1fd feat: cargar dataset cardiovascular desde UCI
* d8f7eb8 chore: agregar notebook principal del pipeline