#### **IMPORTANT:** new REST framework requires to specify Accept header to get the result back. It should set "Accept: application/json" for json return type

#### Data is from the cache not directly from db, so response will be quick (few seconds) but cache gets updated every 10 min so polling faster than that doesn't give any advantage.

###  To retrieve the data from **Active** requests (active requests mean request whose states are not "*-archived") 

```
GET /wmstatsserver/data/filtered_requests?[key]=[value]&mask=[key] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch
```

* 'key' is the property in the request document (i.e. RequestStatus, PrepID, etc) 'value' is the specific value matches the property value in the request document. (key and value are case sensitive)

* for the same keys, it works as 'or' operator i.e.) RequestStatus=running-open&RequestStatus=running-closed will select requests where the RequestStatus is "running-open" OR "running-closed"

* from the different keys, it works as 'and' operator i.e) RequestStatus=running-open&PrepID=ABC will select request where the RequestStatus is "running-open" AND PrepID is ABC.
 
* mask controls output property. It will returns specified output by mask, i.e.) mask=Campaign&mask=PrepID will return only Campaign and PrepID (also RequestName is always returned without setting the mask explicitly)

* if the key specified for mask doesn't exists it returns null for that key


* example
```
https://cmsweb.cern.ch/wmstatsserver/data/filtered_requests?RequestStatus=new&RequestStatus=assignment-approvedCampaign=PhaseIIFall16LHEGS82&mask=MCPileup&mask=Campaign

will return something like this

{"result": [
 {
  "MCPileup": null, 
  "RequestStatus": "new", 
  "RequestName": "pdmvserv_task_HIG-PhaseIIFall16LHEGS82-00018__v1_T_170228_162325_5100", 
  "Campaign": "PhaseIIFall16LHEGS82"
},{
  "MCPileup": [
    "/MinBias_TuneCUETP8M1_14TeV-pythia8/PhaseIIFall16GS82-90X_upgrade2023_realistic_v1-v1/GEN-SIM"
  ], 
  "RequestStatus": "assignment-approved", 
  "RequestName": "pdmvserv_task_HIG-PhaseIIFall16LHEGS82-00021__v1_T_170126_092925_1311", 
  "Campaign": "PhaseIIFall16LHEGS82"
},{
  "MCPileup": null, 
  "RequestStatus": "assignment-approved", 
  "RequestName": "pdmvserv_task_HIG-PhaseIIFall16LHEGS82-00018__v1_T_170228_165502_3011", 
  "Campaign": "PhaseIIFall16LHEGS82"
},{
  "MCPileup": null, 
  "RequestStatus": "assignment-approved", 
  "RequestName": "pdmvserv_task_HIG-PhaseIIFall16LHEGS82-00018__v1_T_170228_170033_676", 
  "Campaign": [
    "PhaseIIFall16DR82", 
    "PhaseIIFall16LHEGS82"
  ]
}]}

```

###  Retrieving a list of protected LFNs
This API is meant to provide a list of *unmerged* LFNs that are undergoing in the workload management system (by retrieving the workflow property: `OutputModulesLFNBases`).
It includes transient output LFNs as well as the final unmerged LFNs.

Workflows in one of the following statuses are considered as active in the system:
```
['assigned', 'staging', 'staged', 'acquired',
'running-open', 'running-closed', 'force-complete',
'completed', 'closed-out']
```

The REST API is `protectedlfns`
```
GET /wmstatsserver/data/protectedlfns HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch
```

###  Retrieving a final list of protected LFNs
This API behaves very similar to `protectedlfns`, the only difference is that `protectedlfns_final` does **not** yield transient output LFNs (those defined by KeepOutput=True, and/or TransientOutputModules).
It relies on the workflow property: `OutputDatasets`, then it builds the unmerged LFNs based on the output dataset names.

The REST API is `protectedlfns_final`
```
GET /wmstatsserver/data/protectedlfns_final HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch
```