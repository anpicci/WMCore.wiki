### **IMPORTANT:** new REST framework requires to specify Accept header to get the result back. It should set "Accept: application/json" for json return type

## To create and update request (data need to passed as request body part)
1. To create the request - need POST request

```   
POST /reqmgr2/data/request HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch
```

json format of data example:
[ReReco example](https://github.com/dmwm/WMCore/blob/master/test/data/ReqMgr/requests/DMWM/ReReco.json#L3)

2. update

```
PUT /reqmgr2/data/request/[request_name] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch
```

json format of data example: [ReReco example](https://github.com/dmwm/WMCore/blob/master/test/data/ReqMgr/requests/DMWM/ReReco.json#L3)

## To retrieve the data

```
GET /reqmgr2/data/request?name=[request_name] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

GET /reqmgr2/data/request?status=[request_status] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

* you can't retrieve *-archived status with this call.

GET /reqmgr2/data/request?request_type=[request_type] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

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

GET /reqmgr2/data/request?team=[team] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

GET /reqmgr2/data/request?mc_pileup=[mc_pileup] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch

GET /reqmgr2/data/request?data_pileup=[data_pileup] HTTP/1.1
Accept: application/json
Host: cmsweb.cern.ch
```

return format
```
{"result": [ {requestname: {key: value}, ....}, {requestname: {key: value}, ....}, ...]}
```

```
{"result": [
 {"pdmvserv_TSG-RunIISpring15MiniAODv2-00006_00082_v0__151012_002749_6757": 
  {"InputDataset": "/QCD_Pt-170to300_EMEnriched_TuneCUETP8M1_13TeV_pythia8/RunIISpring15DR74-Asympt25ns_MCRUN2_74_V9-v1/AODSIM", 
   "KeepStepOneOutput": true, 
   "Group": "ppd", 
   "CustodialSites": [], 
   "TimePerEvent": 1.5, 
   "Requestor": "pdmvserv", "ProcessingString": "74X_mcRun2_asymptotic_v2", "ScramArch": "slc6_amd64_gcc491", "SizePerEvent": 60, "Memory": 1980, "PrepID": "TSG-RunIISpring15MiniAODv2-00006", "AutoApproveSubscriptionSites": ["T1_US_FNAL_Disk"], "CustodialSubType": "Replica", "RequestType": "ReDigi", "OpenRunningTimeout": 43200, "InputDatasetTypes": {}, "OutputDatasets": ["/QCD_Pt-170to300_EMEnriched_TuneCUETP8M1_13TeV_pythia8/RunIISpring15MiniAODv2-74X_mcRun2_asymptotic_v2-v1/MINIAODSIM"], "TotalInputEvents": 5735584, "RequestDate": [2015, 10, 11, 22, 27, 49], "AcquisitionEra": "RunIISpring15MiniAODv2", "PrimaryDataset": "QCD_Pt-170to300_EMEnriched_TuneCUETP8M1_13TeV_pythia8", "CouchDBName": "reqmgr_config_cache", "CMSSWVersion": "CMSSW_7_4_14", "NonCustodialSites": ["T1_US_FNAL_Disk"], "RequestSizeFiles": 0, "CouchWorkloadDBName": "reqmgr_workload_cache", "RequestPriority": 85000, "SiteWhitelist": ["T1_IT_CNAF", "T1_FR_CCIN2P3", "T2_CH_CSCS", "T1_US_FNAL", "T1_UK_RAL"], "SubscriptionPriority": "Low", "ProcessingVersion": "1", "Teams": ["production"], "TotalEstimatedJobs": 308, "RequestTransition": [{"Status": "new", "DN": null, "UpdateTime": 1444602475}, {"Status": "assignment-approved", "DN": null, "UpdateTime": 1444602478}, {"Status": "assigned", "DN": null, "UpdateTime": 1444626489}, {"Status": "acquired", "DN": null, "UpdateTime": 1444628716}, {"Status": "running-open", "DN": null, "UpdateTime": 1444634598}], "RequestName": "pdmvserv_TSG-RunIISpring15MiniAODv2-00006_00082_v0__151012_002749_6757", "RequestString": "TSG-RunIISpring15MiniAODv2-00006_00082_v0_", "InputDatasets": ["/QCD_Pt-170to300_EMEnriched_TuneCUETP8M1_13TeV_pythia8/RunIISpring15DR74-Asympt25ns_MCRUN2_74_V9-v1/AODSIM"], "CouchURL": "https://cmsweb.cern.ch/couchdb", "RequestorDN": "/DC=ch/DC=cern/OU=computers/CN=pdmvserv/cms-pdmv-op.cern.ch", "RequestWorkflow": "https://cmsweb.cern.ch/couchdb/reqmgr_workload_cache/pdmvserv_TSG-RunIISpring15MiniAODv2-00006_00082_v0__151012_002749_6757/spec", "Campaign": "RunIISpring15MiniAODv2", "GlobalTag": "74X_mcRun2_asymptotic_v2", "RunWhitelist": [], "DbsUrl": "https://cmsweb.cern.ch/dbs/prod/global/DBSReader", "TotalInputLumis": 33873, "SoftwareVersions": ["CMSSW_7_4_14"], "NonCustodialSubType": "Replica", "TotalInputFiles": 501, "SiteBlacklist": [], "inputMode": "couchDB", "_id": "pdmvserv_TSG-RunIISpring15MiniAODv2-00006_00082_v0__151012_002749_6757", "RequestStatus": "running-open", "RequestNumEvents": 5735584, "StepOneConfigCacheID": "30023f7472b29a6fc01590e4fc94b72d"}}
]}
```