# Apache Airflow for DLME Configuration

## Terminology

### Provider
### Collection
### Driver

#### Currently supported Drivers:

- csv
- iiif
- oai

## Intake Catalogs

The `catalog.yaml` file is where the provider configurations are stored. For data providers with multiple collections, nesting [catalogs](https://intake.readthedocs.io/en/latest/catalog.html#catalog-nesting) is supported.

- structure
