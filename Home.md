# Monitoring Platform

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

* Launch the Matlab Statistical Data Analyzer (to do)
* Launch the Weka Statistical Data Analyzer (to do)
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
        where KB_IP_ADDRESS and KB_LISTENING_PORT should be replaced with the actual IP address and listening port of the KB.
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

## Vienna Demo
* Follow the [Installation instructions](#installation-instructions).
* Upload the deployment model to the KB:
    * Browse to http://KB_IP_ADDRESS:KB_LISTENING_PORT/sparql.tpl
    * Perform the following SPARQL update:

        ```
        PREFIX mo:<http://www.modaclouds.eu/rdfs/1.0/monitoring/> INSERT DATA { mo:FrontendVM-1 a mo:VM . mo:FrontendVM-1 mo:id "FrontendVM" . mo:FrontendVM-1 mo:cloudProvider "Amazon" . mo:FrontendVM-1 mo:numberOfCpus "1" . mo:FrontendVM-1 mo:started "true" . }
        ```
    * Alternatively, use the s-update script provided in the Fuseki installation directory:

        ```
        jena-fuseki-1.0.1/s-update --service http://KB_IP_ADDRESS:KB_LISTENING_PORT/modaclouds/kb/update --file=query_file.ru
        ```
        where query_file.ru is a file containing the update query above.
* Launch a data collector instance on the machine you want to monitor (to do)
* Launch Graphite (to do)
(to do)