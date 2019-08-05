This documentation is meant to describe the architecture, behaviour and APIs for the ReqMgr2 Microservice Transferor module, which is responsible for executing all the necessary input data placement before an workflow can get acquired by global workqueue and the underlying agents.

For the record - given that those abbreviations will be mentioned several times in this document - here is their meaning:
GQE: global workqueue element
LQE: local workqueue element

## Architecture proposal based on request status in ReqMgr2
As previously discussed, we decided not to rely on GQE information in order to create transfer requests because it would be too heavy on CouchDB and thus it wouldn't deliver a good performance.

This ReqMgr2-based model though, assumes that the MicroService would have to parse the request spec and find out what exactly are the input datasets/blocks, pileup and parent data. It also assumes there would be another (micro)service monitoring those transfer requests and driving work acquisition.

Here is how we envision it to work:
1. Unified assigns a workflow (request transition from `assignment-approved` to `assigned`)
2. MS Transferor queries for requests in `assigned`, parses their spec in order to find whether there are any input data that needs to be placed (contacting DBS to get the final list of blocks to be transferred). A given request might have the following input data type:
  * zero or one input primary dataset
  * zero or one parent dataset
  * zero to two pileup datasets
3. With the overall list of data to replicate, create transfer requests based on:
  * SiteWhitelist used during the workflow assignment
  * campaign configuration
  * unified configuration
  * estimated amount of work
  * anything else from the "black box logic"
4. For each workflow, we need to persist the transfer request IDs - and some extra information - in CouchDB. See this gist for details on the document schema: https://gist.github.com/amaltaro/72599f995b37a6e33566f3c749143154#file-transferor_format-json-L32
5. Once all transfer requests were successfully made, update the request status `assigned -> staging`
  * if there is nothing to be transferred (no input at all), then update the request status once again `staging -> staged`

After this stage, we'd have to rely on the MSMonitor thread to monitor the status of the transfer requests and take actions on the requests when needed. For a full description of the MSMonitor component, please refer to: https://github.com/dmwm/WMCore/wiki/ReqMgr2-MicroService-Monitor


## ReqMgr2 MicroService APIs
The MicroService is a data-service which provides set of APIs to perform certain actions. Its general architecture is shown below:
![MicroServiceArchitecture](https://github.com/dmwm/WMCore/blob/master/doc/MicroServices/UnifiedTransferor_v2.png)

In particular the [WMCore MicroService](https://github.com/dmwm/WMCore/tree/master/src/python/WMCore/Services/MicroService) provides an interface to perform Unified actions, such as fetch requests from ReqMgr2 data-services, obtain necessary informations for data placement and place requests of assigned workflows into data placement system [PhEDEx](https://github.com/dmwm/PhEDEx).

### Available APIs
#### GET APIs
- **/microservice/data** provides basic information about MicroService. It returns the following information:
```
{"result": [
 {"microservice": "UnifiedTransferorManager", "request": {}, "results": {"status": {}}}
]}
```
- **/microservice/data/status** provides detailed information about requests in MicroService. It returns the following information:
```
curl --cert $X509_USER_CERT --key $X509_USER_KEY -X GET -H "Content-type: application/json" https://cmsweb-testbed.cern.ch/microservice/data/status

{"result": [
 {"microservice": "UnifiedTransferorManager", "request": {}, "results": {"status": {}}}
]}
```
#### POST APIs
- **/microservice/data** allows to send specific request to MicroService

post request to process some state
```
curl -X POST -H "Content-type: application/json" -d '{"request":{"process":"assignment-approved"}}' http://localhost:8822/microservice/data
```

obtain results about specific workflow
```
curl --cert $X509_USER_CERT --key $X509_USER_KEY -X POST -H "Content-type: application/json" -d '{"request":{"task":"amaltaro_StepChain_DupOutMod_Mar2019_Validation_190322_105219_7255"}}' https://cmsweb-testbed.cern.ch/microservice/data

{"result": [
 {"amaltaro_StepChain_DupOutMod_Mar2019_Validation_190322_105219_7255": {"completed": 100}}
]}
```