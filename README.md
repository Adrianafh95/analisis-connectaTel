# Análisis de uso de clientes de ConnectaTel

## Objetivo

Analizar cómo usan los clientes de ConnectaTel (México y Colombia) los servicios de llamadas y mensajes, para identificar patrones de consumo, detectar valores atípicos, segmentar a los usuarios y proponer mejoras en la oferta de planes. El análisis usa información registrada hasta 2024.

## Datasets

| Archivo | Contenido | Filas | Descarga |
|---|---|---|---|
| `plans.csv` | Precio, minutos, mensajes y GB incluidos, y costos por extra | 2 | [plans.csv](https://drive.google.com/uc?export=download&id=17Mkcs9rRWwiC_gaqVBYuFieON7s9v7Bn) |
| `users_latam.csv` | Edad, ciudad, fecha de registro, plan y fecha de baja (churn) | 4.000 | [users_latam.csv](https://drive.google.com/uc?export=download&id=17wuqxalUsUnw9PXvCN2_UaAz6xeS9B0T) |
| `usage.csv` | Llamadas (duración) y mensajes (longitud) | 40.000 | [usage.csv](https://drive.google.com/uc?export=download&id=11T8MQf-ouxJu9tia4F8aNpY7M_fb9O4h) |

## Etapas del análisis

1. **Carga y exploración:** dimensiones, tipos de datos y primeras filas.
2. **Calidad de datos:** valores nulos, sentinels (`-999` en edad, `?` en ciudad) y fechas fuera de rango.
3. **Limpieza:** reemplazo de la edad inválida por la mediana, y marcado como nulos de las ciudades `?` y las fechas de registro posteriores a 2024.
4. **Perfil por usuario:** cantidad de mensajes, cantidad de llamadas y minutos de llamada.
5. **Visualización y outliers:** histogramas por plan, boxplots y método IQR.
6. **Segmentación:**
   - Por uso: *Bajo uso* (menos de 5 llamadas y menos de 5 mensajes), *Uso medio* (menos de 10 de cada uno) y *Alto uso* (resto).
   - Por edad: *Joven* (menos de 30), *Adulto* (30 a 59) y *Adulto Mayor* (60 o más).
7. **Análisis ejecutivo:** conclusiones y recomendaciones comerciales.

## Cómo ejecutar el notebook en Google Colab

1. Abre [Google Colab](https://colab.research.google.com/).
2. Selecciona **Archivo > Subir cuaderno** y elige el archivo `.ipynb` del proyecto.
3. Descarga los tres archivos CSV con los enlaces de la tabla.
4. En el panel **Archivos** de Colab, súbelos con esos mismos nombres.
5. Cambia las rutas en la celda de carga:

   ```python
   plans = pd.read_csv('/content/plans.csv')
   users = pd.read_csv('/content/users_latam.csv')
   usage = pd.read_csv('/content/usage.csv')
   ```

6. Selecciona **Entorno de ejecución > Ejecutar todas**.

## Guía de reproducción local

1. Clona o descarga este repositorio.
2. Instala las dependencias:

   ```bash
   pip install pandas numpy seaborn matplotlib jupyter
   ```

3. Guarda los tres CSV en una carpeta `datasets/` junto al notebook.
4. En la celda de carga, usa rutas relativas, por ejemplo `datasets/plans.csv`.
5. Inicia Jupyter con `jupyter notebook`, abre el notebook y selecciona **Restart & Run All**.

Las celdas deben ejecutarse en orden, porque la limpieza y la segmentación dependen de los pasos anteriores.
