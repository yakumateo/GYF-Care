# GYF Care

Asignación de pacientes a hospitales con teoría de grafos, para el curso de Complejidad Algorítmica de la UPC (2025). Trabaja
con 1 400 registros de pacientes que incluyen gravedad, distrito y coordenadas, sin nombres ni documentos.

**Stack:** Python · Streamlit · NetworkX · pandas · Folium · OpenRouteService

## Dos versiones

| Versión | Qué contiene |
|---|---|
| [`algoritmos`](https://github.com/yakumateo/GYF-Care/tree/algoritmos) | Algoritmos y datos en este repositorio. Es la mejor para leer el código |
| `main` | Solo la interfaz. Consulta los datos y los algoritmos a un backend que ya no está en línea |

## Algoritmos en la rama `algoritmos`

- **Asignación greedy** y **flujo de costo mínimo**, en [`domain/algorithms.py`](https://github.com/yakumateo/GYF-Care/blob/algoritmos/domain/algorithms.py).
- **Union-Find** para unir departamentos y ampliar la búsqueda de hospitales, en [`infrastructure/ufds_service.py`](https://github.com/yakumateo/GYF-Care/blob/algoritmos/infrastructure/ufds_service.py).

La interfaz de `main` también compara Dijkstra y Bellman-Ford, pero ese cálculo ocurre en el backend.

## Cómo ejecutar la versión con algoritmos

```bash
git clone https://github.com/yakumateo/GYF-Care.git
cd GYF-Care
git checkout algoritmos
pip install -r requirements.txt
streamlit run streamlit_app.py
```

Las rutas por carretera necesitan una clave propia de [OpenRouteService](https://openrouteservice.org/), en la variable `ORS_API_KEY`.

## Autoría

Proyecto de curso desarrollado en su mayor parte por [Yaku Mateo Guzmán](https://github.com/yakumateo), con aportes de un compañero
en la interfaz y el backend.
