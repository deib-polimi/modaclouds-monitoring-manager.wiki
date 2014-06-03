# BOC Case Study

## Deployment

After launching the KB and uploading the ontology, upload your system deployment model using the following REST query:

```
Method: POST
Path: /modaclouds/kb/update
Body content type: application/sparql-update
Body content: PREFIX mo:<http://www.modaclouds.eu/rdfs/1.0/monitoring/> INSERT DATA { mo:War1 a mo:InternalComponent . mo:War1 mo:id "War" . mo:War1 mo:requiredComponent mo:BLTier2 . mo:BLTier2 a mo:InternalComponent . mo:BLTier2 mo:id "BLTier" . mo:BLTier2 mo:requiredComponent mo:SQLDB1 . mo:SQLDB1 a mo:InternalComponent . mo:SQLDB1 mo:id "SQLDB" . mo:SQLDB1 mo:requiredComponent mo:WinVM1 . mo:WinVM1 a mo:VM . mo:WinVM1 mo:id "WinVM" . mo:WinVM1 mo:cloudProvider "Flexiant" . mo:WinVM1 mo:numberOfCpus "0" . mo:BLTier2 mo:requiredComponent mo:WinVM1 . mo:War1 mo:requiredComponent mo:Tomcat1 . mo:Tomcat1 a mo:InternalComponent . mo:Tomcat1 mo:id "Tomcat" . mo:Tomcat1 mo:requiredComponent mo:WinVM1 . mo:War1 mo:requiredComponent mo:BLTier1 . mo:BLTier1 a mo:InternalComponent . mo:BLTier1 mo:id "BLTier" . mo:BLTier1 mo:requiredComponent mo:SQLDB1 . mo:BLTier1 mo:requiredComponent mo:WinVM1 . mo:BLTier1 mo:started "false" . mo:War1 mo:requiredComponent mo:BLTier0 . mo:BLTier0 a mo:InternalComponent . mo:BLTier0 mo:id "BLTier" . mo:BLTier0 mo:requiredComponent mo:SQLDB1 . mo:BLTier0 mo:requiredComponent mo:WinVM1 . mo:BLTier0 mo:started "false" . mo:War1 mo:started "false" .  }
```
(The query was generated using [knowledge-base-api v1.0.2](https://github.com/deib-polimi/modaclouds-knowledge-base-api/tree/v1.0.2). See classes it.polimi.modaclouds.monitoring.kb.examples.UploadDeploymentModel and it.polimi.modaclouds.monitoring.kb.examples.BOCDeployment)

Information about methods provided by the WAR are still missing

## Monitoring rules

* Monitoring rule to observe CPU Utilization on WinVMs grouped by VM

```xml
<monitoringRules xmlns="http://www.modaclouds.eu/xsd/1.0/monitoring_rules_schema">
	<monitoringRule timeWindow="60" timeStep="60" id="cpuRule">
		<monitoredTargets>
			<monitoredTarget class="VM" id="WinVM"/>
		</monitoredTargets>
		<collectedMetric metricName="CpuUtilization">
			<parameter name="samplingProbability">1</parameter>
			<parameter name="samplingTime">10</parameter>
		</collectedMetric>
		<metricAggregation aggregateFunction="Average" groupingClass="VM"/>
		<actions>
			<action name="OutputMetric">
				<parameter name="name">WinVMCPUUtilization</parameter>
			</action>
		</actions>
	</monitoringRule>
</monitoringRules>
```
* Monitoring rule to observe RAM

```xml
<monitoringRules xmlns="http://www.modaclouds.eu/xsd/1.0/monitoring_rules_schema">
	<monitoringRule timeWindow="60" timeStep="60" id="ramRule">
		<monitoredTargets>
			<monitoredTarget class="VM" id="WinVM"/>
		</monitoredTargets>
		<collectedMetric metricName="Ram">
			<parameter name="samplingProbability">1</parameter>
			<parameter name="samplingTime">10</parameter>
		</collectedMetric>
		<metricAggregation aggregateFunction="Average" groupingClass="VM"/>
		<actions>
			<action name="OutputMetric">
				<parameter name="name">WinVMRAM</parameter>
			</action>
		</actions>
	</monitoringRule>
</monitoringRules>
```