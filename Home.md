# Monitoring Platform - Current Release (draft - ongoing update...)

## Components

### Server side
* **MODAClouds Monitoring Manager 1.1.1** [[repo](https://github.com/deib-polimi/modaclouds-monitoring-manager)]
  * offers a rest interface for interacting with the platform
  * configures and orchestrate the all platform
* **Apache Jena Fuseki 1.1.0** (Knowledge Base) [[web page](http://jena.apache.org/documentation/serving_data/index.html)]
  * rdf storage over HTTP
  * contains deployment model and configuration objects
* **rsp-services-csparql 0.4.6-modaclouds** (Deterministic Data Analyzer) [[repo](https://github.com/deib-polimi/rsp-services-csparql)]
  * customization for MODAClouds project of [rsp-services-csparql](https://github.com/streamreasoning/rsp-services-csparql), an rdf stream processor over HTTP
  * filters and analyzes monitoring data for verifying conditions and/or producing new metrics through simple aggregations
* **MODAClouds Matlab Statistical Data Analyzer** (ongoing integration with new version of the platform) [[repo](https://github.com/imperial-modaclouds/modaclouds-sda)]
  * analyzes monitoring data for producing new metrics through statistical aggregations
* **MODAClouds Weka Statistical Data Analyzer** (ongoing integration with new version of the platform) [[repo](https://github.com/imperial-modaclouds/modaclouds-sda-weka)]
  * analyzes monitoring data for producing new metrics through statistical aggregations
* **MODAClouds Metrics Explorer** (ongoing integration with new version of the platform)
  * a tool for rendering monitoring data through a webapp
  * based on [[Graphite](http://graphite.wikidot.com)]

### Client side
* **MODAClouds Data Collector Factory 0.2.2** [[repo](https://github.com/deib-polimi/modaclouds-data-collector-factory)]
  * java library for creating new data collectors or adapting existing ones
  * offers an high level interface for interacting with the platform
  * maintains the data collector configuration updated and local
* **MODAClouds Data Collector 1.1** [[repo](https://github.com/imperial-modaclouds/modaclouds-data-collectors)]
  * standalone application for data collection of several infrastructure level metrics
  * implements the Data Collector Factory 0.2.1 library
* **MODAClouds Application Level DC** [[repo](https://github.com/deib-polimi/modaclouds-app-level-dc)]
  * java library for collecting monitoring data at application level by means of aspect oriented programming
* **MODAClouds QoS and Monitoring Data Models 2.1.3** [[repo](https://github.com/deib-polimi/modaclouds-qos-models)]
  * java library for QoS Constraints and Monitoring Rules validation
  * creation of Monitoring Rules from QoS Constraints
  * serialization and deserialization of QoS Constraints and Monitoring Rules
  * java representation of resources used for describing the deployment model
* **MODAClouds Metrics ObServer 3.0** [[repo](https://github.com/deib-polimi/modaclouds-metrics-observer)]
  * java library offering the required rest server and required deserialization for receiving monitoring data as observer
  * a CSV observer is provided as example and for testing purpose, which serializes monitoring data in csv format on the standard output

## Installation instructions

### Server Side
* Install the MODAClouds Monitoring Manager 1.1.1 (MM): instructions [here](https://github.com/deib-polimi/modaclouds-monitoring-manager/blob/master/doc/user-manual.md#installation).
* Install Apache Jena Fuseki 1.1.0 (KB):

  ```
  wget http://apache.panu.it//jena/binaries/jena-fuseki-1.1.0-distribution.tar.gz
  tar -xvf jena-fuseki-1.1.0-distribution.tar.gz
  ```
* Install rsp-services-csparql 0.4.6-modaclouds (DDA): instructions [here](https://github.com/deib-polimi/rsp-services-csparql/blob/master/README.md#installation).
* Install MODAClouds Matlab Statistical Data Analyzer: todo
* Install MODAClouds Weka Statistical Data Analyzer: todo
* Install MODAClouds Metrics Explorer: todo

### Client Side
* Install MODAClouds Data Collector Factory 0.2.1 (todo: move instruction to its repo)
  * Requirements:
    * Java 7 JDK
    * Apache Maven 3+
    * git
  
  ```
  git clone https://github.com/deib-polimi/modaclouds-data-collectors.git
  cd modaclouds-data-collectors
  git checkout tags/v1.1.1
  mvn package assembly:single
  cd ..
  ```


[...]

* Launch the Knowledge Base
    ```
    jena-fuseki-1.0.1/fuseki-server --update --port=KB_LISTENING_PORT --config=moda_fuseki_configuration.ttl
    ```
    setting the desired KB_LISTENING_PORT and where moda_fuseki_configuration.ttl is the following configuration file:
    ```
    @prefix fuseki:  <http://jena.apache.org/fuseki#> .
    @prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
    @prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#> .
    @prefix tdb:     <http://jena.hpl.hp.com/2008/tdb#> .
    @prefix ja:      <http://jena.hpl.hp.com/2005/11/Assembler#> .
    @prefix :        <#> .
    [] rdf:type fuseki:Server ;
       fuseki:services (
         <#service1> 
       ) .

    <#service1>  rdf:type fuseki:Service ;
        fuseki:name                       "modaclouds/kb" ;
        fuseki:serviceQuery               "query" ;
        fuseki:serviceQuery               "sparql" ;
        fuseki:serviceUpdate              "update" ;
        fuseki:serviceUpload              "upload" ;
        fuseki:serviceReadWriteGraphStore "data" ;
        fuseki:dataset           <#dataset> ;
        .
 
    <#dataset> rdf:type      tdb:DatasetTDB ;
        tdb:location "modaclouds_kb_ds" ;
        ja:context [ ja:cxtName "arq:queryTimeout" ;  ja:cxtValue "1000" ] ;
        tdb:unionDefaultGraph true ;
         .
    ```
    You can change the datastore location folder modifying the tdb_location property (currently "modaclouds_kb_ds"). The folder will be automatically created.

* Upload the [ontology](https://raw.githubusercontent.com/deib-polimi/modaclouds-qos-models/master/metamodels/monitoringontology/monitoring_ontology.ttl) to the KB

    ```
    jena-fuseki-1.0.1/s-put http://KB_IP_ADDRESS:KB_LISTENING_PORT/modaclouds/kb/data default monitoring_ontology.ttl
    ```
* Launch the Deterministic Data Analyzer

    ```
    java -jar rsp-services-csparql-0.4.4.jar PATH_TO_SETUP_PROPERTIES
    ```
    where setup.properties is:
   		
    ```
    #RSP Server generic properties (leave empty)
    rsp_server.static_resources.path=
    #Rest server properties
    csparql_server.port=DDA_LISTENING_PORT
    csparql_server.version=0.4.4
    csparql_server.host_name=DDA_URL
    #Csparql Engine properties
    csparql_engine.enable_timestamp_function=true
    csparql_engine.send_empty_results=false
    csparql_engine.activate_inference=false
    #If inference is activated set the rules file path (or URL). The default reasoner is RDFS. (leave empty)
    csparql_engine.inference_rule_file=
    ```
    setting the desired DDA_LISTENING_PORT and setting DDA_URL to the same address used by DCs and Monitoring Manager to access the DDA (e.g., if all services are deployed on the same machine http://localhost:DDA_LISTENING_PORT)

* Launch the Matlab Statistical Data Analyzer
    * Requirements
    
        * JDK 1.7 or higher from http://www.java.com/
        * Matlab Compiler Runtime (MCR) version R2013a from http://www.mathworks.co.uk/products/compiler/mcr/
        * xorg and openbox packages: sudo apt-get install xorg openbox (Debian)

    * Install
    
     In order to install the SDAs, the following steps must be performed.

     a. Replace the MCR built-in old version java with the newest JRE version, e.g.:
     ```bash
     cp -r /usr/lib/jvm/jdk1.7.0/jre/ /usr/local/MATLAB/MATLAB Compiler Runtime/v81/sys/java/jre/glnxa64/
     ```
     b. Replace the MCR built-in old version httpcore.jar with the latest JRE one:
     ```bash
     cd /usr/local/MATLAB/MATLAB Compiler Runtime/v81/java/jarext/axis2/
     mv httpcore.jar httpcore backup.jar
     cd <the folder containing the latest httpcore.jar>
     sudo cp httpcore.jar /usr/local/MATLAB/MATLAB Compiler Runtime/v81/java/jarext/axis2/
     ```
   
    * Launch
     ```
     sudo ./run_main.sh
     ```
* Launch the Weka Statistical Data Analyzer

    ```
    java -jar sda-weka-1.0-jar-with-dependencies <port>
    ```
* Launch a Data Collector instance on every machine where the application to be monitored is running

    ```
    java -Djava.library.path=hyperic-sigar-1.6.4/sigar-bin/lib/ -jar data-collector-1.0.3-jar-with-dependencies.jar VM_URI MODE
    ```
    where VM_URI should be replaced with the URI of the monitored machine and MODE determines the way to find the configurations. MODE can be either "kb", which means to use the knowledge base from where configurations will be periodically pulled, or "file", which means to use the configuration files.
* Launch the Monitoring Manager

    ```
    java -jar monitoring-manager-1.0.3.jar 
    ```
    having in the same folder the following files
    * kb.properties:
        ```
        kb_server.port=KB_LISTENING_PORT
        kb_server.address=KB_IP_ADDRESS
        ```
        where KB_IP_ADDRESS and KB_LISTENING_PORT should be replaced with the actual IP address and listening port of the KB
    * monitoring_manager.properties:

        ```
        mm_server.port=MONITORING_MANAGER_LISTENING_PORT
        dda_server.port=DDA_LISTENING_PORT
        matlab_sda_server.port=MATLAB_SDA_LISTENING_PORT
        java_sda_server.port=WEKA_SDA_LISTENING_PORT
        dda_server.address=DDA_IP_ADDRESS
        matlab_sda_server.address=MATLAB_SDA_ADDRESS
        java_sda_server.address=WEKA_SDA_ADDRESS
        ```
        where addresses and ports should be replaced with the actual values.
* Launch the Metrics Observer (Graphite)
_to do_

## Vienna Demo
* Follow the [Installation instructions](#installation-instructions)
* Upload the deployment model to the KB
    * Browse to http://KB_IP_ADDRESS:KB_LISTENING_PORT/sparql.tpl
    * Perform the following SPARQL update

        ```
        PREFIX mo:<http://www.modaclouds.eu/rdfs/1.0/monitoring/> INSERT DATA { mo:FrontendVM-1 a mo:VM . mo:FrontendVM-1 mo:id "FrontendVM" . mo:FrontendVM-1 mo:cloudProvider "Amazon" . mo:FrontendVM-1 mo:numberOfCpus "1" . mo:FrontendVM-1 mo:started "true" . }
        ```
    * Alternatively, use the s-update script provided in the Fuseki installation directory

        ```
        jena-fuseki-1.0.1/s-update --service http://KB_IP_ADDRESS:KB_LISTENING_PORT/modaclouds/kb/update --file=query_file.ru
        ```
        where query_file.ru is a file containing the update query above.
* Launch a data collector instance on the machine you want to monitor the CPU passing the URI of the machine (it must be the same URI used in the deployment model uploaded to the KB)

    ```
    java -Djava.library.path=hyperic-sigar-1.6.4/sigar-bin/lib/ -jar data-collector-1.0.3-jar-with-dependencies.jar http://www.modaclouds.eu/rdfs/1.0/monitoring/FrontendVM-1
    ```
* Launch the textual observer
    ```
    java -jar jsonObserver-PORT8123.jar
    ```
    which will listen on port 8123 and print whatever receives at path /v1/results
* Launch the Metrics Explorer (Graphite)
    _to do_
* Install the following rule on the Monitoring Platform

    ```xml
    <monitoringRules xmlns="http://www.modaclouds.eu/xsd/1.0/monitoring_rules_schema">
		<monitoringRule timeWindow="15" timeStep="15" label="CPU Forecast rule" id="cpuFCRule">
			<monitoredTargets>
				<monitoredTarget class="VM" id="FrontendVM"/>
			</monitoredTargets>
			<collectedMetric metricName="CpuUtilization" inherited="false">
				<parameter name="samplingProbability">1</parameter>
				<parameter name="samplingTime">5</parameter>
			</collectedMetric>
			<metricAggregation aggregateFunction="ForecastingTimeSeriesARMA" groupingClass="CloudProvider">
				<parameter name="returnedMetric">CpuForecast</parameter>
				<parameter name="autoregressive">1</parameter>
				<parameter name="movingAverage">1</parameter>
				<parameter name="forecastPeriod">5</parameter>
			</metricAggregation>
			<condition>METRIC &gt;= 0.2</condition>
			<actions>
				<action name="OutputMetric">
					<parameter name="name">CpuForecastViolation</parameter>
				</action>
			</actions>
		</monitoringRule>
	</monitoringRules>
    ```
    using the [API](https://github.com/deib-polimi/modaclouds-monitoring-manager/blob/master/doc/api.md) provided by the monitoring manager

    ```
    POST http://MONITORING_MANAGER_ADDRESS:MONITORING_MANAGER_LISTENING_PORT/v1/monitoring-rules
    ```
    passing the above monitoring rule as body of the request
* Retrieve the observable metrics
 
    ```
    GET http://MONITORING_MANAGER_ADDRESS:MONITORING_MANAGER_LISTENING_PORT/v1/metrics
    ```
* Attach the textual observer as observer of the metric defined by the monitoring rule action
 
    ```
    POST http://MONITORING_MANAGER_ADDRESS:MONITORING_MANAGER_LISTENING_PORT/v1/metrics/CpuForecastViolation
    ```
    passing the URL of the textual observer: http://TEXTUAL_OBSERVER_ADDRESS:8123/v1/results
* Attach the metrics explorer as observer of the metric defined by the monitoring rule action
 
    ```
    POST http://MONITORING_MANAGER_ADDRESS:MONITORING_MANAGER_LISTENING_PORT/v1/metrics/CpuForecastViolation
    ```
    passing the URL of the metrics explorer: http://METRICS_EXPLORER_ADDRESS:9998/graphiteMetricsService/sendMetrics
* Load the CPU of the monitoring machine. For example running the following command:

    ```
    dd if=/dev/zero of=/dev/null
    ```
* Whenever the predicted CPU is greater than 20%, both the textual observer and graphite will receive and output the computed metric