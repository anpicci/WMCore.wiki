## For users

1. [[Definition of request arguments | Request-Types-Arguments ]]
2. [[Definition of request status | Request-Status ]]
3. [[Design document | https://twiki.cern.ch/twiki/bin/view/CMS/ReqMgrSystemDesign]] (Old - original)

## RequestManager2 Overview

1. Provide the tools for request creation and management(REST API, Web GUI) 
1. Validate the requests parameters.
1. Manage the request life cycle (in terms of providing tools to update status, priority and other parameters) 
1. Store the request data in DB (couch db backend)
1. Provide search tools on request data (REST API, Web GUI)

## DBBackends (CouchDB)
1. reqmgr_workload_cache: stores request metadata and spec files. 
1. reqmgr_config_cache: stores config files for parameter set which is used by RuntimeScritpt and CMSSW
1. reqmgr_auxiliary: stores config files to control components - users can use this to control agent functionality
1. wmdatamining: stores the data for request summary periodically to provide historical overview (deprecated)
