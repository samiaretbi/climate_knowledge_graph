# Climate change and natural disasters

This knowledge graph connects greenhouse gas emissions, temperature changes and natural disasters from 2010 to 2023. The notebooks use SPARQL to query GraphDB and plot the results in Python.

Start with the [Group 3 report](reports/climate_change_group_3.pdf) for the data sources, ontology design and reasoning examples. The notebooks include saved charts that can be viewed without a running database.

## Competency questions

| Notebook | What it shows |
| --- | --- |
| [01 · Emissions and temperature](notebooks/01_emissions_and_temperature.ipynb) | Annual global emissions and average temperature increases |
| [02 · Disaster frequency](notebooks/02_temperature_and_disaster_frequency.ipynb) | Annual disaster counts alongside temperature changes |
| [03 · Disaster impacts](notebooks/03_disaster_impacts_by_type.ipynb) | Frequency, reported impacts and associated temperatures by disaster type |

## Run the notebooks

1. Create a GraphDB repository and import [climate_ontology.ttl](ontology/climate_ontology.ttl) as Turtle. This file already includes the schema and individual records.
2. Copy the repository's SPARQL query endpoint from GraphDB Workbench.
3. From the project root, install the Python packages in a virtual environment and launch Jupyter.

```sh
python -m pip install jupyterlab pandas numpy matplotlib seaborn rdflib SPARQLWrapper
python -m jupyter lab
```

4. Open any notebook. The saved endpoint points to the original computer. In a working copy, set `endpoint_url` in notebooks 01 and 02 or `sparql_endpoint` in notebook 03 to your repository URL. For a local repository named `Project`, this is typically `http://localhost:7200/repositories/Project`.
5. Run the cells in order. The notebooks are independent. If the endpoint reports an unknown `xsd` prefix, register `xsd` for `http://www.w3.org/2001/XMLSchema#` in the repository.

## Files

- `ontology/components/` holds the TBox (schema) and ABox (individuals) for inspection. The ABox relies on prefix declarations from the TBox. Use the complete ontology for import.
- `archive/` preserves an earlier ontology and four query drafts from Jupyter checkpoints. The notebooks contain the queries used for the final figures.

## Credits

Knowledge and Data 2025, Vrije Universiteit Amsterdam, Group 3. Samia Retbi Majrissi, Hanane Loukili, Dora Khoshimova and Shi-Yan Wassens.
