# BOC Case Study

## Deployment

After launching the platform upload the following deployment model as described in the [doc](https://github.com/deib-polimi/modaclouds-monitoring-manager/wiki#how-to-keep-the-deployment-model-updated).

``` json
{
  "cloudProviders": [
    {
      "id": "Flexiant"
    }
  ],
  "vMs": [
    {
      "numberOfCPUs": 2,
      "cloudProvider": "Flexiant",
      "type": "WinVM",
      "id": "WinVM1"
    }
  ],
  "internalComponents": [
    {
      "requiredComponents": [
        "SQLDB1",
        "WinVM1"
      ],
      "providedMethods": [],
      "type": "BLTier",
      "id": "BLTier1"
    },
    {
      "requiredComponents": [
        "WinVM1"
      ],
      "providedMethods": [],
      "type": "SQLDB",
      "id": "SQLDB1"
    },
    {
      "requiredComponents": [
        "SQLDB1",
        "WinVM1"
      ],
      "providedMethods": [],
      "type": "BLTier",
      "id": "BLTier3"
    },
    {
      "requiredComponents": [
        "Tomcat1",
        "BLTier1",
        "BLTier3",
        "BLTier2"
      ],
      "providedMethods": [],
      "type": "War",
      "id": "War1"
    },
    {
      "requiredComponents": [
        "WinVM1"
      ],
      "providedMethods": [],
      "type": "Tomcat",
      "id": "Tomcat1"
    },
    {
      "requiredComponents": [
        "SQLDB1",
        "WinVM1"
      ],
      "providedMethods": [],
      "type": "BLTier",
      "id": "BLTier2"
    }
  ]
}
```
The model was generated using class [it.polimi.modaclouds.monitoring.deployment_examples.BOCDeployment](https://github.com/deib-polimi/modaclouds-monitoring-manager/blob/master/src/main/java/it/polimi/modaclouds/monitoring/deployment_examples/BOCDeployment.java).

## Monitoring rules

* Monitoring rule to observe CPU Utilization on WinVMs grouped by VM

```xml
<monitoringRules xmlns="http://www.modaclouds.eu/xsd/1.0/monitoring_rules_schema">
	<monitoringRule timeWindow="60" timeStep="60" id="cpuRule">
		<monitoredTargets>
			<monitoredTarget class="VM" type="WinVM"/>
		</monitoredTargets>
		<collectedMetric metricName="CPUUtilization">
			<parameter name="samplingProbability">1</parameter>
			<parameter name="samplingTime">10</parameter>
		</collectedMetric>
		<metricAggregation aggregateFunction="Average" groupingClass="VM"/>
		<actions>
			<action name="OutputMetric">
				<parameter name="resourceId">ID</parameter>
				<parameter name="metric">WinVMCPUUtilization</parameter>
				<parameter name="value">METRIC</parameter>
			</action>
		</actions>
	</monitoringRule>
</monitoringRules>
```