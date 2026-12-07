# telecom-analysis
[README.md](https://github.com/user-attachments/files/35977486/README.md)
# ConnectaTel | Análisis de comportamiento de clientes

## 1. Descripción y objetivo

ConnectaTel es una empresa de telecomunicaciones con operaciones en México y Colombia. Este proyecto analiza los datos registrados hasta 2024 para comprender el comportamiento de los clientes en el uso de llamadas y mensajes, identificar valores atípicos y segmentar a los usuarios según su edad y nivel de consumo.

El objetivo de negocio es identificar oportunidades para optimizar los planes comerciales, mejorar la experiencia del cliente y orientar futuras estrategias de retención.

## 2. Datasets utilizados

| Archivo | Registros | Columnas | Descripción |
|---|---:|---:|---|
| `plans.csv` | 2 | 8 | Planes Básico y Premium, tarifas, minutos, mensajes, GB incluidos y costes adicionales. |
| `users_latam.csv` | 4.000 | 8 | Identificadores, nombres, edad, ciudad, fecha de registro, plan y fecha de abandono. |
| `usage.csv` | 40.000 | 6 | Actividad de los usuarios: tipo de evento, fecha, duración de llamadas y longitud de mensajes. |

Los datasets originales están disponibles en los siguientes enlaces:

- [plans.csv](https://drive.google.com/uc?export=download&id=17Mkcs9rRWwiC_gaqVBYuFieON7s9v7Bn)
- [users_latam.csv](https://drive.google.com/uc?export=download&id=17wuqxalUsUnw9PXvCN2_UaAz6xeS9B0T)
- [usage.csv](https://drive.google.com/uc?export=download&id=11T8MQf-ouxJu9tia4F8aNpY7M_fb9O4h)

## 3. Herramientas y tecnologías

- Python 3
- pandas: manipulación, limpieza y agregación de datos.
- NumPy: operaciones numéricas.
- Matplotlib y Seaborn: visualización de datos.
- Jupyter Notebook / Google Colab: desarrollo y documentación.
- GitHub: publicación y control de versiones.

## 4. Etapas del análisis

1. **Exploración inicial:** carga de archivos CSV, revisión de dimensiones, tipos de datos y estructura.
2. **Evaluación de calidad:** identificación de valores nulos, sentinels, fechas fuera de rango y posibles inconsistencias.
3. **Limpieza:** sustitución de edades inválidas (`-999`) por la mediana válida, conversión de `?` en ciudad a valores nulos y corrección de fechas posteriores a 2024. Conservación de nulos estructurales en las variables de actividad.
4. **Integración y estadísticas descriptivas:** agregación de mensajes, llamadas y minutos por `user_id` y combinación con la información de clientes para construir `user_profile`.
5. **Visualización y outliers:** histogramas por tipo de plan, boxplots y detección de valores atípicos mediante el rango intercuartílico (IQR).
6. **Segmentación:** clasificación de clientes por edad y consumo, con visualización mediante gráficos de barras.
7. **Análisis ejecutivo:** interpretación de resultados y formulación de recomendaciones comerciales.

## 5. Segmentación de clientes

### Por nivel de uso

| Segmento | Criterio |
|---|---|
| Bajo uso | Menos de 5 llamadas y menos de 5 mensajes. |
| Uso medio | Menos de 10 llamadas y menos de 10 mensajes, sin pertenecer al grupo de bajo uso. |
| Alto uso | 10 o más llamadas o 10 o más mensajes. |

Los usuarios sin información de consumo quedan sin clasificar.

### Por edad

| Segmento | Criterio |
|---|---|
| Joven | Menor de 30 años. |
| Adulto | De 30 a 59 años. |
| Adulto Mayor | 60 años o más. |

## 6. Principales resultados

- El segmento de uso medio predomina, con aproximadamente el 74 % de los clientes, seguido del bajo uso (19 %) y alto uso (7 %).
- Los adultos representan aproximadamente el 50 % de la base de clientes, seguidos de los adultos mayores (31 %) y jóvenes (19 %).
- Entre los 3.999 usuarios con métricas de consumo disponibles, se registró un promedio de 5,52 mensajes, 4,48 llamadas y 23,32 minutos de llamadas durante el periodo analizado.
- Los histogramas de llamadas y mensajes muestran patrones visualmente similares entre los planes Básico y Premium.
- Se identificaron outliers superiores en mensajes, llamadas y minutos, con máximos de 17 mensajes, 15 llamadas y 155,69 minutos, respectivamente. Se conservaron por su posible relevancia comercial.
- Se detectaron 40 fechas de registro fuera del periodo de análisis (1 % de los usuarios).

Los porcentajes de segmentación son aproximaciones obtenidas de los gráficos.

## 7. Recomendaciones de negocio

- Evaluar un plan Lite para clientes de bajo consumo.
- Priorizar estrategias de fidelización para el segmento de uso medio.
- Investigar ofertas personalizadas para clientes de alto uso.
- Revisar la diferenciación entre los planes Básico y Premium considerando también el consumo de GB.
- Analizar el churn y la rentabilidad por segmento antes de implementar cambios comerciales.
- Mejorar las reglas de validación y el seguimiento de valores atípicos.

## 8. Cómo ejecutar el notebook

### Opción A: Google Colab

1. Descarga el archivo `.ipynb` del repositorio y los tres CSV desde los enlaces anteriores.
2. Abre [Google Colab](https://colab.research.google.com/).
3. Selecciona **Archivo > Subir notebook** y carga el archivo `.ipynb`.
4. En el panel de archivos de Colab, crea una carpeta `datasets` dentro de `/content` y sube los tres CSV.
5. Adapta la celda original de carga de datos a las rutas de Colab:

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

plans = pd.read_csv('/content/datasets/plans.csv')
users = pd.read_csv('/content/datasets/users_latam.csv')
usage = pd.read_csv('/content/datasets/usage.csv')
```

6. Selecciona **Entorno de ejecución > Ejecutar todo**.

### Opción B: Jupyter Notebook local

Instala las dependencias desde una terminal:

```bash
python -m pip install pandas numpy matplotlib seaborn notebook
jupyter notebook
```

Coloca el notebook y la carpeta `datasets` en el mismo directorio. Cambia las rutas originales `/datasets/` por rutas relativas `datasets/` y ejecuta todas las celdas en orden.

## 9. Estructura sugerida del repositorio

```text
connectatel-customer-analysis/
├── README.md
├── connectatel_analysis.ipynb
└── datasets/
    ├── plans.csv
    ├── users_latam.csv
    └── usage.csv
```

El nombre del notebook es orientativo. Si los datos contienen información personal o restricciones de distribución, no publiques los CSV: utiliza los enlaces autorizados y evita exponer nombres o identificadores en las salidas públicas.

## 10. Guía de reproducción y validación

- Utilizar los tres CSV originales, sin aplicar modificaciones manuales.
- Reiniciar el kernel y ejecutar todas las celdas de principio a fin.
- Comprobar las dimensiones iniciales: `(2, 8)`, `(4000, 8)` y `(40000, 6)`.
- Verificar la eliminación de los sentinels tratados y de las fechas de registro posteriores a 2024.
- Revisar que las métricas agregadas tengan 3.999 valores disponibles y que el cliente restante no se clasifique incorrectamente como alto uso.
- Comparar las estadísticas descriptivas, los histogramas, los boxplots y los segmentos con los resultados documentados.

## 11. Limitaciones

El análisis no incluye consumo real de GB, ingresos ni costes por cliente. Los segmentos de edad y uso se estudiaron por separado, por lo que no se ha demostrado una relación entre ambas variables. Los 50 registros de actividad sin fecha requieren tratamiento específico para análisis temporales. Las recomendaciones son hipótesis comerciales que deben validarse con información adicional.
