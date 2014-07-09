# Softeam Case Study

## Deployment

After launching the KB and uploading the ontology, upload your system deployment model using the following REST query:

```
Method: POST
Path: /modaclouds/kb/update
Body content type: application/sparql-update
Body content: PREFIX mo:<http://www.modaclouds.eu/rdfs/1.0/monitoring/> INSERT DATA { mo:ServerApp1 a mo:InternalComponent . mo:ServerApp1 mo:id "ServerApp" . mo:ServerApp1 mo:requiredComponent mo:AgentApp0 . mo:AgentApp0 a mo:InternalComponent . mo:AgentApp0 mo:id "AgentApp" . mo:AgentApp0 mo:requiredComponent mo:MainAgent0 . mo:MainAgent0 a mo:VM . mo:MainAgent0 mo:id "MainAgent" . mo:MainAgent0 mo:cloudProvider "Amazon" . mo:MainAgent0 mo:numberOfCpus "0" . mo:MainAgent0 mo:started "false" . mo:AgentApp0 mo:started "false" . mo:ServerApp1 mo:requiredComponent mo:AdministrationServer1 . mo:AdministrationServer1 a mo:VM . mo:AdministrationServer1 mo:id "AdministrationServer" . mo:AdministrationServer1 mo:cloudProvider "Amazon" . mo:AdministrationServer1 mo:numberOfCpus "0" . mo:AdministrationServer1 mo:started "false" . mo:ServerApp1 mo:requiredComponent mo:AgentApp1 . mo:AgentApp1 a mo:InternalComponent . mo:AgentApp1 mo:id "AgentApp" . mo:AgentApp1 mo:requiredComponent mo:MainAgent1 . mo:MainAgent1 a mo:VM . mo:MainAgent1 mo:id "MainAgent" . mo:MainAgent1 mo:cloudProvider "Amazon" . mo:MainAgent1 mo:numberOfCpus "0" . mo:MainAgent1 mo:started "false" . mo:AgentApp1 mo:started "false" . mo:ServerApp1 mo:started "false" .  }
```
(The query was generated using [knowledge-base-api](https://github.com/deib-polimi/modaclouds-knowledge-base-api). See classes it.polimi.modaclouds.monitoring.kb.examples.UploadDeploymentModel and it.polimi.modaclouds.monitoring.kb.examples.SofteamDeployment)

## Monitoring rules

```xml
<monitoringRules xmlns="http://www.modaclouds.eu/xsd/1.0/monitoring_rules_schema">
    <monitoringRule timeWindow="60" timeStep="60" id="cpuRule">
        <monitoredTargets>
            <monitoredTarget class="VM" id="AdministrationServer"/>
        </monitoredTargets>
        <collectedMetric metricName="CPUUtilization">
            <parameter name="samplingTime">10</parameter>
        </collectedMetric>
        <metricAggregation aggregateFunction="Average" groupingClass="VM"/>
        <actions>
            <action name="OutputMetric">
                <parameter name="name">AdministrationServerCPUUtilization</parameter>
            </action>
        </actions>
    </monitoringRule>
</monitoringRules>
```