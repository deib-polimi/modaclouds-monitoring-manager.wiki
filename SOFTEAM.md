# Softeam Case Study

## Deployment

After launching the KB and uploading the ontology, upload your system deployment model using the following REST query:

```
Method: POST
Path: /modaclouds/kb/update
Body content type: application/sparql-update
Body content: PREFIX mo:<http://www.modaclouds.eu/rdfs/1.0/monitoring/> INSERT DATA {   }
```
(The query was generated using [knowledge-base-api v1.0.2](https://github.com/deib-polimi/modaclouds-knowledge-base-api/tree/v1.0.2). See classes it.polimi.modaclouds.monitoring.kb.examples.UploadDeploymentModel and it.polimi.modaclouds.monitoring.kb.examples.SofteamDeployment)

## Monitoring rules
