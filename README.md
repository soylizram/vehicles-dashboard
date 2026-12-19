# Panel de control de anuncios de coches en EE. UU.

Aplicación web con Streamlit que visualiza el conjunto de datos de anuncios de venta de coches en EE. UU. (`vehicles_us.csv`).

## Aplicación desplegada

La aplicación está desplegada en Render: https://vehicles-dashboard-lce5.onrender.com/

## Contenido del repositorio

- `app.py`: aplicación de Streamlit con un histograma del kilometraje y un gráfico de dispersión de kilometraje frente a precio.
- `vehicles_us.csv`: conjunto de datos de anuncios de coches.
- `requirements.txt`: dependencias del proyecto.
- `notebooks/EDA.ipynb`: análisis exploratorio de datos.

## Ejecución local

```bash
pip install -r requirements.txt
streamlit run app.py
```
