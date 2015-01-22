# Softeam Case Study

## Deployment

After launching the platform upload the following deployment model as described in the [doc](https://github.com/deib-polimi/modaclouds-monitoring-manager/wiki#how-to-keep-the-deployment-model-updated).

``` json
{
  "cloudProviders": [
    {
      "id": "Amazon"
    }
  ],
  "vMs": [
    {
      "numberOfCPUs": 2,
      "cloudProvider": "Amazon",
      "type": "AdministrationServer",
      "id": "AdministrationServer1"
    },
    {
      "numberOfCPUs": 2,
      "cloudProvider": "Amazon",
      "type": "MainAgent",
      "id": "MainAgent2"
    },
    {
      "numberOfCPUs": 2,
      "cloudProvider": "Amazon",
      "type": "MainAgent",
      "id": "MainAgent1"
    }
  ],
  "internalComponents": [
    {
      "requiredComponents": [
        "MainAgent2"
      ],
      "providedMethods": [],
      "type": "AgentApp",
      "id": "agentApp2"
    },
    {
      "requiredComponents": [
        "AdministrationServer1"
      ],
      "providedMethods": [],
      "type": "ServerApp",
      "id": "ServerApp1"
    },
    {
      "requiredComponents": [
        "MainAgent1"
      ],
      "providedMethods": [],
      "type": "AgentApp",
      "id": "agentApp1"
    }
  ]
}
```
The model was generated using class [it.polimi.modaclouds.monitoring.deployment_examples.SofteamDeployment](https://github.com/deib-polimi/modaclouds-monitoring-manager/blob/master/src/main/java/it/polimi/modaclouds/monitoring/deployment_examples/SofteamDeployment.java).

## Monitoring rules

```xml
<monitoringRules xmlns="http://www.modaclouds.eu/xsd/1.0/monitoring_rules_schema">
    <monitoringRule timeWindow="60" timeStep="60" id="cpuRule">
        <monitoredTargets>
            <monitoredTarget class="VM" type="AdministrationServer"/>
        </monitoredTargets>
        <collectedMetric metricName="CPUUtilization">
            <parameter name="samplingTime">10</parameter>
        </collectedMetric>
        <metricAggregation aggregateFunction="Average" groupingClass="VM"/>
        <actions>
            <action name="OutputMetric">
                <parameter name="resourceId">ID</parameter>
                <parameter name="metric"> AdministrationServerCPUUtilization </parameter>
                <parameter name="value">METRIC</parameter>
            </action>
        </actions>
    </monitoringRule>
</monitoringRules>
```