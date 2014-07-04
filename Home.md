# Monitoring Platform

## Components
* [Monitoring Manager](https://github.com/deib-polimi/modaclouds-monitoring-manager)
* Knowledge Base (KB): [Fuseki](http://jena.apache.org/documentation/serving_data/index.html), Apache product
* [Deterministic Data Analyzer (DDA)](https://github.com/streamreasoning/rsp-services-csparql)
* [Matlab Statistical Data Analyzer (Matlab-SDA)](https://github.com/imperial-modaclouds/modaclouds-sda)
* [Weka Statistical Data Analyzer (Weka-SDA)](https://github.com/imperial-modaclouds/modaclouds-sda-weka)
* [Data Collectors (DC)](https://github.com/imperial-modaclouds/modaclouds-data-collectors)
* [Application Level DC](https://github.com/deib-polimi/modaclouds-app-level-dc)
* [Textual Observer](https://www.dropbox.com/s/ki48alit56w4igy/jsonObserver-PORT8123.jar)
* Metrics Explorer (Graphite)

## Installation instructions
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
    java -jar rsp-services-csparql-0.4.3.jar
    ```
    having in the same folder the following files
    * logback.xml:

        ```xml
        <configuration>

			<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
				<filter class="ch.qos.logback.classic.filter.ThresholdFilter">
					<level>ERROR</level>
				</filter>
				<encoder>
					<pattern>
						%d{HH:mm:ss.SSS} [%thread] %-5level %logger - %msg%n
					</pattern>
				</encoder>
			</appender>
			<appender name="FILE_ERROR" class="ch.qos.logback.core.FileAppender">
				<file>log/csparql_server_error.log</file>
				<append>true</append>
				<filter class="ch.qos.logback.classic.filter.ThresholdFilter">
					<level>ERROR</level>
				</filter>
				<encoder>
					<pattern>
						%d{HH:mm:ss.SSS} [%thread] %-5level %logger - %msg%n
					</pattern>
				</encoder>
			</appender>
			<appender name="FILE_DEBUG" class="ch.qos.logback.core.FileAppender">
				<file>log/csparql_server_debug.log</file>
				<append>true</append>
				<filter class="ch.qos.logback.classic.filter.ThresholdFilter">
					<level>DEBUG</level>
				</filter>
				<encoder>
					<pattern>
						%d{HH:mm:ss.SSS} [%thread] %-5level %logger - %msg%n
					</pattern>
				</encoder>
			</appender>
			<appender name="CSPARQL_ENGINE" class="ch.qos.logback.core.FileAppender">
				<file>log/csparql_engine_perferomance.log</file>
				<append>true</append>
				<filter class="ch.qos.logback.classic.filter.ThresholdFilter">
					<level>DEBUG</level>
				</filter>
				<encoder>
					<pattern>
						%d{HH:mm:ss.SSS} [%thread] %-5level %logger - %msg%n
					</pattern>
				</encoder>
			</appender>

			<logger name="eu.larkc.csparql.sparql.jena.JenaEngine">
				<appender-ref ref="CSPARQL_ENGINE" />
			</logger>
	
			<logger name="org.apache.jena.riot.*" level="OFF" />
	
			<logger name="ch.qos.logback.*" level="OFF" />

			<root level="DEBUG">
				<appender-ref ref="STDOUT" />
			</root>
			<root level="ERROR">
				<appender-ref ref="FILE_ERROR" />
			</root>
			<root level="DEBUG">
				<appender-ref ref="FILE_DEBUG" />
			</root>

		</configuration>
    ```
    * setup.properties:

		```
		#Rest server properties
		csparql_server.port=DDA_LISTENING_PORT
		csparql_server.version=0.4.3
		csparql_server.host_name=http://www.modaclouds.eu/monitoring
		#Csparql Engine properties
		csparql_engine.enable_timestamp_function=true
		csparql_engine.send_empty_results=false
		csparql_engine.activate_inference=false
		#If inference is activated set the rules file path (or URL). The default reasoner is RDFS.
		#csparql_engine.inference_rule_file=inference_rules_files/transitive.rules
		```
        setting the desired DDA_LISTENING_PORT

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
    java -Djava.library.path=hyperic-sigar-1.6.4/sigar-bin/lib/ -jar data-collector-1.0-jar-with-dependencies.jar VM_URI mode
    ```
    where VM_URI should be replaced with the URI of the machine and the mode determines the way to find the configurations. "kb" means to use the knowledge base and "file" means to use the configuration files.
* Launch the Monitoring Manager

    ```
    java -jar monitoring-manager-1.0.1.jar 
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
    java -Djava.library.path=hyperic-sigar-1.6.4/sigar-bin/lib/ -jar data-collector-1.0-jar-with-dependencies.jar http://www.modaclouds.eu/rdfs/1.0/monitoring/FrontendVM-1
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