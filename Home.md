Welcome to the WMCore wiki, powered by GitHub.

# Introduction

This wiki is meant to provide a description as complete as possible of the different applications of the Workflow Management system (ReqMgr2, WMStats, GlobalWorkQueue, WMAgent) on what they do and how they do it. (WMCore library is also used for other applications, [DBS](https://github.com/dmwm/DBS/),[CRABServer](https://github.com/dmwm/CRABServer) 
[CRABClient](https://github.com/dmwm/CRABClient) and [WmAgentScript](https://github.com/CMSCompOps/WmAgentScripts)

If you are a developer, this should help you get on track to start making changes to the code but you must also checkout the [developers tutorials for DMWM](https://cms-http-group.web.cern.ch/cms-http-group/tutorials/index.html). Finally, there is no better documentation than the code itself if you want to work with the project, you'll likely spend many hours just going through it even after reading this.

If you are a non-developer, this will give you basic overview on WMAgent System.

# General information for both users (data operators) and developers

## Workflow Management System Overview 

The following pages contain detailed information about the different projects and how they work.

### [[WM Overview | WMOverview]]

### [[WMAgent | WMAgent]]

### [[ReqMgr | Request-Manager]]

### [[WorkQueue | WorkQueue]]

### [[WMStats | WMStats]]

## Some MicroServices documentation

This section lists some important MicroService links, currently including the MSTransferor, MSMonitor and MSOutput components.

* [[MicroServices REST APIs | ReqMgr2-MicroService-APIs]]
* [[MicroService Transferor | ReqMgr2-MicroService-Transferor]]
* [[MicroService Monitor | ReqMgr2-MicroService-Monitor]]
* [[MicroService Output | ReqMgr2-MicroService-Output]]

## Some important logics and concept on the system.

This section contains special pages which describe a particular phenomenon in the system, usually the information here can be inferred after reading the project pages completely. 

* [[Workflow creation and assignment definition | Workflow-creation-and-assignment-definition]]
* [[Request Types and Arguments | Request-Types-Arguments]]
* [[TaskChain vs StepChain | TaskChain-vs-StepChain]]
* [[StepChain Parentage | StepChain-Parentage]]

* [[How is a request divided to jobs and submitted? | workflow-for-job-creation-and-submission]]
* [[How is the location of data resolved? | Location-Flow]]
* [[Deterministic Pileup | Deterministic-Pileup]]
* [[TimePerEvent convention | TimePerEvent-convention]]
* [[Job priority handling in Agent system | Job-priority-handling-in-Agent-system]]
* [[GPU Support in WMCore | GPU-Support]]

## Installation (Deployment): 

Deploy agent (assume condor is already installed and connected to global pool. For Oracle backend, oracle account should already set up.

* [[WMAgent deployment script | WMAgent-deployment]]
* [[How to patch production machine | patching-production-machine]]
* [[DMWM deploy document | https://cms-http-group.web.cern.ch/cms-http-group/tutorials/environ/rpm-dev.html]]
* [[Central services deployment instructions | Deploy-central-services-in-a-VM]]

## Usage and APIs
* [[Injecting, assigning and validating test requests | Injecting,-assigning-and-validating-test-requests]]
* [[Store result requests | StoreResults-requests]]
* [[ReqMgr2 APIs | Request-Manager-(ReqMgr2)-REST-APIs]]
* [[WMStats APIs | WMStats-Server-REST-APIs]]
* [[ReqMgr2 MicroService APIs | ReqMgr2-MicroService-APIs]] (not yet in production)

## Operations-related documents
* [[various operation documents | https://twiki.cern.ch/twiki/bin/view/CMSPublic/CompOpsWorkflowTeam]]
* [[workqueue couch db replication procedure | workqueue-couch-db-replication-procedure]]

## Monitoring documentation
* [[WMAgent monitoring documentation | WMAgent-monitoring]]
* [[Global WorkQueue monitoring documentation | Global-WorkQueue-monitoring]]
* [[ReqMgr2 monitoring documentation | ReqMgr2-monitoring]]
* [[Prometheus AlertManager wrapper APIs | Prometheus-AlertManager-wrapper-APIs]]
* [[Monitoring of CMSWEB services with Prometheus AlertManager | Monitoring-of-CMSWEB-services-with-Prometheus-AlertManager]]

## Trouble shooting
* [[WMAgent/ReqMgr/WorkQueue trouble shooting | trouble shooting]]

# Information for Developers

## Development Tutorial
* [[New WMCore member setup | WMCore-new-member-setup]]
* [[WMCore developer responsibilities | WMCore-developer-responsibilities]]
* [[Setting up WMCore developing environment using github | Developing-against-WMCore]]
* [[Useful git commands | git-commands]]

## Test setup
* [[How to set up unittest env (linux) | setup-wmcore-unittest]]
* [[How to set up WMCore central services in a CERN VM | Deploy-central-services-in-a-VM]]
* [[All about Jenkins and our automated tests | Understanding-Jenkins]]
* [[How to patch production/test machine (apply patches to WMAgent) | patching-production-machine]]
* [[Injecting, assigning and validating test requests | Injecting,-assigning-and-validating-test-requests]]
* [[Debugging, log locations | Deugging,-log-locations]]
* [[Give access to other users to your vm | vm-access-to-other-user]]

## Issue tracking and release procedure
* [[Tagging and Releasing | TaggingAndReleasing]]
* [[Creating issues | create-issues]]
* [[release document | release document]]

## CMS Development Tools and Support
* [[DMWM tutorial | https://cms-http-group.web.cern.ch/cms-http-group/tutorials/index.html]]
* [[DMWM build document | https://cms-http-group.web.cern.ch/cms-http-group/tutorials/environ/dmwm-build.html]]
* [[DMWM deploy document | https://cms-http-group.web.cern.ch/cms-http-group/tutorials/environ/rpm-dev.html]]

## Some Implementation details
* [[WMBS (db backend for WMAgent)| WMBS]]
* [[CouchDB Diagram | CouchDB-Diagram]]
* [[Workqueue replication procedure | workqueue-couch-db-replication-procedure]]
* [[JobSplitting Argorithms | JobSplitting-Argorithms]]

## On going developments

### DMWM deployment transition (packaging with PyPi and using docker)
* [[Improving WMAgent deployment | Improving-WMAgent-deployment]] (temporary transitional plan)
* [[DWWM packaging with PyPi | DMWM-Packaging-with-PyPi]]
* [[WMCore with Docker | Docker-and-WMCore]]

### Python3 Transition
* [[list of things need to be done manually | python3-transition]]
* [[List of futurize stage2 fixes | List-of-futurize-stage-2-fixes]]

### PhEDEx to Rucio Transition
* [[PhEDEx to Rucio Transition | PhEDEx-to-Rucio-Transition]]
* [[Rucio data management plan | https://github.com/dmwm/CMSRucio/wiki/Draft-Rucio-data-management-plan]]

### WMAgent Refactoring (dividing jobs in work units)
* [[Overview | WMAgent-refactoring-to-track-work-not-jobs]]
* [[Implementation | Implementation-WMAgent-Refactoring]]

### Unified Porting
* [[Plan | Unified-Porting]]
* [[Transferor module | ReqMgr2-MicroService-Transferor]]

### Go transition
* [[WorkQueue GO implementation | WorkQueue-GO-implementation]]

## Miscellaneous
* [[Building a new python spec file with dependency | Building-a-new-python-spec-file---virtualenv]]
* [[Profiling the memory usage of a function | Profiling-the-memory-usage-of-a-function]]
* [[WMCore dependencies on other projects | Package-dependency-by-application]] (need to be updated)

## Deprecated and/or outdated documents 
Just keeping them for the information and reference purposed or need to be updated and put in a proper category.
* [[Request creation requirement | reqmgr2-requirements]]
* [[How to set up all-in-one test | all-in-one test]]
* [[BigCouch setup | BigCouch-Setup]]
* [[Accessing the log files from cmsweb | Accessing-the-log-files-from-cmsweb]]
* [[Draining Steps | Draining-Steps]]
* [[Deployment legacy instructions | https://twiki.cern.ch/twiki/bin/viewauth/CMS/WMAgentDeployment]]

