### **IMPORTANT:** new REST framework requires to specify Accept header to get the result back. It should set "Accept: application/json" for json return type

## To create and update request (data need to passed as request body part)
1. To create the request - need POST request

```   
POST /reqmgr2/data/request HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch
```

json format of data example:
[ReReco example](https://github.com/dmwm/WMCore/blob/master/test/data/ReqMgr/requests/DMWM/ReReco_RunBlockWhite.json#L16)

2. To clone the request - need POST request

``` 
POST /reqmgr2/data/request/clone/[request_name] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch
```
```
i.e.
curl --cert $X509_USER_CERT --key $X509_USER_KEY -X POST -H "Content-type: application/json"  -H "Accept: application/json"  -d '{"Step1":{"RequestNumEvents": 4000}}' https://cmsweb.cern.ch/reqmgr2/data/request/clone/wmagent_dmason_NERSCTEST_171102_171002_8020
```
3. update ([] here means user input not the list)

```
PUT /reqmgr2/data/request/[request_name] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch
```
```
To update request priority
i.e PUT /reqmgr2/data/request/[request_name]
Content-type: application/json
Host: cmsweb.cern.ch
Body: {"RequestPriority": 112000}
 
curl --cert $X509_USER_CERT --key $X509_USER_KEY -X PUT -H "Content-type: application/json"  -d '{"RequestPriority": 112000}' https://cmsweb.cern.ch/reqmgr2/data/request/pdmvserv_task_PPD-RunIISpring18wmLHEGS-00001__v1_T_180220_111353_7996
```

json format of data example: [ReReco example](https://github.com/dmwm/WMCore/blob/master/test/data/ReqMgr/requests/DMWM/ReReco_RunBlockWhite.json#L16)


```
4. To assign request with other properties
i.e PUT /reqmgr2/data/request/[request_name]
Content-type: application/json
Host: cmsweb.cern.ch
Body: {"RequestStatus": "assigned", "SiteWhitelist": ["T1_US_FNAL"], ...}}
 
curl --cert $X509_USER_CERT --key $X509_USER_KEY -X PUT -H "Content-type: application/json"  -d "@assingment.json" https://cmsweb.cern.ch/reqmgr2/data/request/pdmvserv_task_PPD-RunIISpring18wmLHEGS-00001__v1_T_180220_111353_7996
```


## To retrieve the data

```
GET /reqmgr2/data/request?name=[request_name] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

GET /reqmgr2/data/request?status=[request_status] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

* you can't retrieve *-archived status with this call. There is special status **ACTIVE** which retrieves all non archived status

GET /reqmgr2/data/request?status=[request_status]&request_type=[request_type] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

* you can't just use request_type only it needs to combined with status

GET /reqmgr2/data/request?status=[request_status]&team=[team] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

* you can't just use team only it needs to combined with status

** following calls can be combined with other key

GET /reqmgr2/data/request?prep_id=[prep_id] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

GET /reqmgr2/data/request?inputdataset=[inputdataset] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

GET /reqmgr2/data/request?outputdataset=[outputdataset] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

GET /reqmgr2/data/request?campaign=[campaign] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

GET /reqmgr2/data/request?mc_pileup=[mc_pileup] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

GET /reqmgr2/data/request?data_pileup=[data_pileup] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

* You can also filter out output by adding mask following will return only OutputDatasets and InputDatasets

GET /reqmgr2/data/request?data_pileup=[data_pileup]&mask=OutputDatasets&mask=InputDataset HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

```

return format
```
{"result": [ {requestname: {key: value}, ....}, 
             {requestname: {key: value}, ....}, ...]}
```

example)

https://cmsweb.cern.ch/reqmgr2/data/request?name=pdmvserv_TSG-RunIISpring15MiniAODv2-00006_00082_v0__151012_002749_6757

```
{"result": [
 {"pdmvserv_TSG-RunIISpring15MiniAODv2-00006_00082_v0__151012_002749_6757": 
  {"InputDataset": "/QCD_Pt-170to300_EMEnriched_TuneCUETP8M1_13TeV_pythia8/RunIISpring15DR74-Asympt25ns_MCRUN2_74_V9-v1/AODSIM", 
   "KeepStepOneOutput": true, 
   "Group": "ppd", 
   "CustodialSites": [], 
   "TimePerEvent": 1.5, 
   "Requestor": "pdmvserv", 
   "ProcessingString": "74X_mcRun2_asymptotic_v2", 
   "ScramArch": "slc6_amd64_gcc491", 
   "SizePerEvent": 60, 
   "Memory": 1980, 
   "PrepID": "TSG-RunIISpring15MiniAODv2-00006", 
   "AutoApproveSubscriptionSites": ["T1_US_FNAL_Disk"], 
   "CustodialSubType": "Replica", 
   "RequestType": "ReDigi", 
   "OpenRunningTimeout": 43200, 
   "InputDatasetTypes": {}, 
   "OutputDatasets": ["/QCD_Pt-170to300_EMEnriched_TuneCUETP8M1_13TeV_pythia8/RunIISpring15MiniAODv2-74X_mcRun2_asymptotic_v2-v1/MINIAODSIM"], 
   "TotalInputEvents": 5735584, 
   "RequestDate": [2015, 10, 11, 22, 27, 49], 
   "AcquisitionEra": "RunIISpring15MiniAODv2", 
   "PrimaryDataset": "QCD_Pt-170to300_EMEnriched_TuneCUETP8M1_13TeV_pythia8", 
   "RequestPriority": 85000, 
   "SiteWhitelist": ["T1_IT_CNAF", "T1_FR_CCIN2P3", "T2_CH_CSCS", "T1_US_FNAL", "T1_UK_RAL"],      
   "SubscriptionPriority": "Low", 
   "ProcessingVersion": "1", 
   "Teams": ["production"], 
   "TotalEstimatedJobs": 308, 
   "RequestTransition": [{"Status": "new", "DN": null, "UpdateTime": 1444602475},
                         {"Status": "assignment-approved", "DN": null, "UpdateTime": 1444602478},       
                         {"Status": "assigned", "DN": null, "UpdateTime": 1444626489}, 
                         {"Status": "acquired", "DN": null, "UpdateTime": 1444628716}, 
                         {"Status": "running-open", "DN": null, "UpdateTime": 1444634598}],      i     
   "RequestName": "pdmvserv_TSG-RunIISpring15MiniAODv2-00006_00082_v0__151012_002749_6757", 
   ...}
]}
```

# REST APIs related to the reqmgr_auxiliary db

## To update agent config in reqmgr_auxiliary db (data need to be passed as request body part)

1. update ([] here means user input not the list)

```
PUT /reqmgr2/data/wmagentconfig/[agent_host_name] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

To update UserDrain status in vocms0999
i.e PUT /reqmgr2/data/wmagentconfig/vocms0999.cern.ch

in request body {'UserDrainMode':True}
```

Example with the curl command line:
```
curl --cert $X509_USER_CERT --key $X509_USER_KEY -X PUT -H "Content-type: application/json" -d '{"UserDrainMode":true}' https://cmsweb.cern.ch/reqmgr2/data/wmagentconfig/vocms0999.cern.ch
```

## To retrieve the agent config data

```
GET /reqmgr2/data/wmagentconfig/[agent_host_name] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

i.e. GET /reqmgr2/data/wmagentconfig/vocms0999.cern.ch
will return following format

{"result": [
 {
  "AgentDrainMode": false, 
  "DiskUseThreshold": 85, 
  "UserDrainMode": true, 
  "NoRetryExitCodes": [
    70, 
    73, 
    8001, 
    8006, 
    8009, 
    8023, 
    8026, 
    50660, 
    50661, 
    50664, 
    71102
  ], 
  "IgnoreDisks": [
    "/lustre/unmerged"
  ]
}]}

```

## Create a new Campaign configuration document in CouchDB
```   
POST /reqmgr2/data/campaignconfig/[CAMPAIGN_NAME] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

e.g.:
curl --cert $X509_USER_CERT --key $X509_USER_KEY -X POST -H "Content-type: application/json" -H "Accept: application/json" -d '{"CampaignName1": {"Key1": "Value1", "Key2": "Value2"}}' https://cmsweb-testbed.cern.ch/reqmgr2/data/campaignconfig/CampaignName1
```

## Fetch data for a given Campaign in CouchDB
```   
GET /reqmgr2/data/campaignconfig/[CAMPAIGN_NAME] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

e.g.:
curl --cert $X509_USER_CERT --key $X509_USER_KEY -X GET -H "Accept: application/json" https://cmsweb-testbed.cern.ch/reqmgr2/data/campaignconfig/CampaignName1
```