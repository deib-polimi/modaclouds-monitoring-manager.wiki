# MODAClouds Tower 4Clouds

## Components

### Server side
* **MODAClouds Monitoring Manager 1.3** [[repo](https://github.com/deib-polimi/modaclouds-monitoring-manager)]
  * offers a rest interface for interacting with the platform
  * configures and orchestrate the all platform
* **Apache Jena Fuseki 1.1.0** (Knowledge Base) [[web page](http://jena.apache.org/documentation/serving_data/index.html)]
  * rdf storage over HTTP
  * contains deployment model and configuration objects
* **rsp-services-csparql 0.4.6.1-modaclouds** (Deterministic Data Analyzer) [[repo](https://github.com/deib-polimi/rsp-services-csparql)]
  * customization for MODAClouds project of [rsp-services-csparql](https://github.com/streamreasoning/rsp-services-csparql), an rdf stream processor over HTTP
  * filters and analyzes monitoring data for verifying conditions and/or producing new metrics through simple aggregations
* **MODAClouds Matlab Statistical Data Analyzer** (ongoing integration with new version of the platform) [[repo](https://github.com/imperial-modaclouds/modaclouds-sda)]
  * analyzes monitoring data for producing new metrics through statistical aggregations
* **MODAClouds Weka Statistical Data Analyzer** (ongoing integration with new version of the platform) [[repo](https://github.com/imperial-modaclouds/modaclouds-sda-weka)]
  * analyzes monitoring data for producing new metrics through statistical aggregations
* **MODAClouds Metrics Explorer** [[repo](https://bitbucket.org/vmunteanu/modaclouds-metric-explorer)]
  * a tool for rendering monitoring data through a webapp
  * based on [[Graphite](http://graphite.wikidot.com)]

### Client side
* **MODAClouds Data Collector Factory 0.3.1** [[repo](https://github.com/deib-polimi/modaclouds-data-collector-factory)]
  * java library for creating new data collectors or adapting existing ones
  * offers an high level interface for interacting with the platform
  * maintains the data collector configuration updated and local
* **MODAClouds Data Collector 1.2** [[repo](https://github.com/imperial-modaclouds/modaclouds-data-collectors)]
  * standalone application for data collection of several infrastructure level metrics
  * implements the Data Collector Factory 0.2.1 library
* **MODAClouds Application Level DC 0.4.1** [[repo](https://github.com/deib-polimi/modaclouds-app-level-dc)]
  * java library for collecting monitoring data at application level by means of aspect oriented programming
* **MODAClouds QoS and Monitoring Data Models 2.2** [[repo](https://github.com/deib-polimi/modaclouds-qos-models)]
  * java library for QoS Constraints and Monitoring Rules validation
  * creation of Monitoring Rules from QoS Constraints
  * serialization and deserialization of QoS Constraints and Monitoring Rules
  * java representation of resources used for describing the deployment model
* **MODAClouds Metrics ObServer 3.0.1** [[repo](https://github.com/deib-polimi/modaclouds-metrics-observer)]
  * java library offering the required rest server and required deserialization for receiving monitoring data as observer
  * a CSV observer is provided as example and for testing purpose, which serializes monitoring data in csv format on the standard output

## Installation

### Server Side
* Install the MODAClouds Monitoring Manager (MM): instructions [here](https://github.com/deib-polimi/modaclouds-monitoring-manager/blob/master/doc/user-manual.md#installation).
* Install Apache Jena Fuseki (KB):

  ```
  wget http://apache.panu.it//jena/binaries/jena-fuseki-1.1.0-distribution.tar.gz
  tar -xvf jena-fuseki-1.1.0-distribution.tar.gz
  ```
* Install rsp-services-csparql (DDA): instructions [here](https://github.com/deib-polimi/rsp-services-csparql/blob/master/README.md#installation).
* Install MODAClouds Matlab Statistical Data Analyzer: todo
* Install MODAClouds Weka Statistical Data Analyzer: todo
* Install MODAClouds Metrics Explorer: instructions [here](https://dev.modaclouds.eu/redmine/projects/modaclouds/repository/entry/WP6/InternalDocs/metric-explorer-installation.pdf)

### Client Side
* Install MODAClouds Data Collector (todo: move installation instructions to its repo)
  * Requirements:
    * Java 7 JDK
    * Apache Maven 3+
    * git
  * Download and install [Collectl 3.6.7](http://collectl.sourceforge.net/)
  * Download and unzip [Sigar 1.6.4](http://sourceforge.net/projects/sigar/)
  * Install the data collector:

    ```
    git clone https://github.com/deib-polimi/modaclouds-data-collectors.git
    cd modaclouds-data-collectors
    git checkout tags/v1.1
    mvn package assembly:single
    cd ..
    ```
  * Set the following environment variables:

    ```
    MODACLOUDS_KNOWLEDGEBASE_ENDPOINT_IP=<KB_IP> (e.g., "127.0.0.1")
    MODACLOUDS_KNOWLEDGEBASE_ENDPOINT_PORT=<KB_PORT> (e.g., "3030") 
    MODACLOUDS_KNOWLEDGEBASE_DATASET_PATH=<KB_PATH> (e.g., "/modaclouds/kb")
    MODACLOUDS_MONITORING_DDA_ENDPOINT_IP=<DDA_IP> (e.g., "127.0.0.1")
    MODACLOUDS_MONITORING_DDA_ENDPOINT_PORT=<DDA_PORT> (e.g., "8175")
    MODACLOUDS_KNOWLEDGEBASE_SYNC_PERIOD=<SYNC_PERIOD> (in seconds, e.g., "10")
    MODACLOUDS_MONITORED_APP_ID=<APP_ID> (e.g., "mic1")
    MODACLOUDS_MONITORED_VM_ID=<VM_ID> (e.g., "frontend1")
    ```

## How to start the platform server
1. Launch the KB

  ```
  cd jena-fuseki-[version]
  ./fuseki-server --update --port <KB_PORT> --loc <KB_DATASTORE_FOLDER> <KB_PATH>
  ```
2. Launch the DDA

  ```
  java -jar rsp-services-csparql/target/rsp-services-csparql-[version].jar <DDA_PORT>
  ```
3. Once the KB and DDA are up (~5 seconds), launch the MM

  ```
  java -jar modaclouds-monitoring-manager/target/monitoring-manager-[version].jar
  ```
4. Launch the Metrics Explorer: instructions [here](https://dev.modaclouds.eu/redmine/projects/modaclouds/repository/entry/WP6/InternalDocs/metric-explorer-installation.pdf)

## How to restart the platform to a clean state
1. Stop the KB, the DDA and the MM
2. Delete the KB datastore folder
3. Start the KB and the DDA
4. Start the MM, once the the KB and DDA are up (~5 seconds)

## How to launch the MODAClouds Data Collector
(todo: move instructions to its repo) Whenever a new machine to be monitored is started a data collector should be started on that machine:

  ```
  java -Djava.library.path=hyperic-sigar-1.6.4/sigar-bin/lib/ -jar data-collector-1.1.jar kb
  ```
Environment variables MODACLOUDS_MONITORED_APP_ID and MODACLOUDS_MONITORED_VM_ID should be set coherently with the deployment model.

## Usage

### How to keep the deployment model updated
In order for the platform to work, the Monitoring Platform must be aware of the deployment model, which must be kept updated with the real system.
For this purpose a REST API was implemented and available at the following endpoint:

  ```
  http://<MM_IP>:<MM_PORT>
  ```
API documentation is available at [this link](https://github.com/deib-polimi/modaclouds-monitoring-manager/blob/master/doc/api.md#model).

### How to install a rule
Monitoring rules are "recipes" that describe what and how the monitoring platform should monitor and how monitoring data should be aggregated. The user can also specify actions to be performed and conditions under which actions should be performed.

A monitoring rule can be installed through the REST API available at the following endpoint:

  ```
  http://<MM_IP>:<MM_PORT>
  ```
API documentation is available at [this link](https://github.com/deib-polimi/modaclouds-monitoring-manager/blob/master/doc/api.md#monitoring-rules).

Documentation about monitoring rules is available at [this link](https://github.com/deib-polimi/modaclouds-qos-models/blob/master/doc/user-manual.md#what-is-a-monitoring-rule).

#### Available Metrics

Monitoring rules work with any data collector which is developed by means of the Data Collector Factory library. Every data collector should provide an xml file containing the list of metrics implemented and the list of parameters required by each metric. This list will be used both for documentation, so that users know how to write monitoring rules, and for the validation performed by the monitoring manager (the list is currently hardcoded, however it will be soon possible to update it at runtime).

The metrics schema is available at [this link](https://github.com/deib-polimi/modaclouds-qos-models/blob/master/metamodels/commons/metrics_schema.xsd). The current default list of metrics is available at [this link](https://github.com/deib-polimi/modaclouds-qos-models/blob/master/src/main/resources/monitoring_metrics.xml).

#### Available Aggregate Functions

The list of currently supported aggregate functions are available at [this link](https://github.com/deib-polimi/modaclouds-qos-models/blob/master/src/main/resources/monitoring_aggregate_functions.xml). If the platform is started with the DDA only (no SDAs), only aggregate functions computed by the DDA will work.

#### Available Actions

The list of currently supported actions are available at [this link](https://github.com/deib-polimi/modaclouds-qos-models/blob/master/src/main/resources/monitoring_actions.xml).

* **OutputMetric**: it creates a new monitoring datum that is observable by [metrics observers](https://github.com/deib-polimi/modaclouds-metrics-observer). Required parameters:
  * **resourceId**: the resource id that each monitoring datum should carry. Use the reserved string `ID` to let the platform automatically set the id of the resource the datum is about. E.g.: when groupingClass is VM, `ID` will be substituted with the id of the vm each aggregated monitoring datum is about.
  * **metric**: the name of the metric generated by the action
  * **value**: the value that each monitoring datum should carry. Use the reserved string `METRIC` to let the platform automatically set either the raw value (in case no aggregation is specified) or the aggregated value.

Coming soon: RestCall, Enable / Disable Rule, Plot.

### How to register an observer

A metric which is created by means of the OutputMetric action can be observed by any component implementing the Metrics ObServer interface.
An observer can be registered through the REST API available at the following endpoint:

  ```
  http://<MM_IP>:<MM_PORT>
  ```
API documentation is available at [this link](https://github.com/deib-polimi/modaclouds-monitoring-manager/blob/master/doc/api.md#metrics).