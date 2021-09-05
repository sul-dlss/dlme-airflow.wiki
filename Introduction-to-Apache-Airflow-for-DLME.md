# Apache Airflow for DLME

Introduction to what airflow is and how it is being used for DLME

## Resources

- This repository
- Airflow documentation
- Airflow AWS Deployment

## Terms

## DAG Dashboard

![DLME Airflow dashboard](https://github.com/aaron-collier/documentation/blob/ca1874859263f3c60e31f544978edd23b0cce40c/dlme-airflow/images/airflow_dashboard.png)

### Important features

- Enable/Disable DAG: A DAG will not run (even manually) unless enabled
- DAG name & tags: Clicking on the label will display the DAG
- Runs: Displayed in Successful/Running/Failed order. Clicking each will display a list of dag runs
- Schedule: How is this DAG scheduled - following cron syntax and special commands (i.e. `@yearly`, `@once`)
- Last Run: Links to DAG view from the most recent DAG run
- Play: Manually trigger the DAG
- Reload: Refresh the DAG definition
- Delete: Delete the DAG

## Default DAG Display - Tree View

![DAG Display - Default, Tree View](https://github.com/aaron-collier/documentation/blob/a8be5f3e5fa1a8e09f9feb92d3f93386aebf7bf8/dlme-airflow/images/airflow_dag_tree_view.png)

## DAG Display - Graph View

![DAG Display - Graph View](https://github.com/aaron-collier/documentation/blob/a8be5f3e5fa1a8e09f9feb92d3f93386aebf7bf8/dlme-airflow/images/airflow_dag_graph_view.png)