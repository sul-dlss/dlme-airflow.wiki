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

### csv 

For csv files, the pandas dtype needs to be specified as intake will attempt to guess the pandas dtype when not specified and it may guess incorrectly.
