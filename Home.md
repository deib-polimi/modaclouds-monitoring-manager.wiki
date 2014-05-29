# Monitoring Platform

## Ready to go installation
* Launch the Knowledge Base
```
./fuseki-server --update --port=KB-LISTENING-PORT --config=moda_fuseki_configuration.ttl
```
where moda_fuseki_configuration.ttl is the following configuration file:
```
@prefix fuseki:  <http://jena.apache.org/fuseki#> .
@prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#> .
@prefix tdb:     <http://jena.hpl.hp.com/2008/tdb#> .
@prefix ja:      <http://jena.hpl.hp.com/2005/11/Assembler#> .
@prefix :        <#> .
[] rdf:type fuseki:Server ;
   fuseki:services (
    #Descrivi i servizi che vuoi esporre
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
You can change the datastore location folder modifying the tdb_location property (currently "modaclouds_kb_ds").

## Vienna Demo
* Follow the [[Ready To Go Installation]]
* Upload the deployment model to the KB:
```
```