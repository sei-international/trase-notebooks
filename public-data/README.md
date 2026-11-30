# Notebooks on Trase's public data

These notebooks query the Trase data shared at [public.deforestationfree.com](https://public.deforestationfree.com/index.html), with DuckDB. Open them in Google Colab to run them in your browser, with nothing to install.

| Notebook | What it shows | |
|---|---|---|
| [Explore Trase data](explore-trase-data.ipynb) | A short start: connect to the data, list the datasets and tables, answer one question, and ask Gemini for more. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sei-international/trase-notebooks/blob/main/public-data/explore-trase-data.ipynb) |
| [Indonesian wood pulp examples](indonesia-wood-pulp-examples.ipynb) | Following the insight [Indonesian pulp exports and deforestation](https://trase.earth/insights/indonesian-pulp-exports-and-deforestation-2025): where the pulp goes, who produces it, forest cleared for pulpwood, a map of concessions, and peat emissions. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sei-international/trase-notebooks/blob/main/public-data/indonesia-wood-pulp-examples.ipynb) |
| [Côte d'Ivoire cocoa examples](cote-divoire-cocoa-examples.ipynb) | Following the insight [Côte d'Ivoire cocoa exports and deforestation](https://trase.earth/insights/cote-d-ivoire-cocoa-exports-and-deforestation-2026): where the cocoa goes, how much can be traced to where it was grown, who exports it, a map of departments, and the forest lost to cocoa. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sei-international/trase-notebooks/blob/main/public-data/cote-divoire-cocoa-examples.ipynb) |

## Run them

In Colab, click *Open in Colab*, then *Runtime → Run all*. You need a Google account. The first cell installs DuckDB, and for the examples, the mapping packages.

To run them on your own computer instead:

```bash
pip install jupyterlab "duckdb>=1.5" pandas matplotlib geopandas folium mapclassify
jupyter lab
```

## The data

The notebooks attach the Trase catalog, read-only, over HTTPS:

```python
import duckdb

con = duckdb.connect()
con.execute("ATTACH 'ducklake:https://public.deforestationfree.com/trase.ducklake' AS trase (READ_ONLY)")
```

Each dataset, one commodity in one country in one version, is a schema such as `indonesia_wood_pulp_v3_2_0`. [public.deforestationfree.com](https://public.deforestationfree.com/index.html) describes its tables and columns and links its methodology.

> **Demo.** public.deforestationfree.com is a trial of a new way of sharing Trase data. It may be incomplete, and may change or go away. For the official Trase data, go to [trase.earth](https://trase.earth).
