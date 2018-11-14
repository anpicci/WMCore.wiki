Welcome to the WMCore wiki, powered by GitHub.

## Introduction

This wiki is meant to provide a description as complete as possible of the different applications of the Workflow Management system (ReqMgr2, WMStats, GlobalWorkQueue, WMAgent) on what they do and how they do it. (WMCore library is also used for other applications, [DBS](https://github.com/dmwm/DBS/),[CRABServer](https://github.com/dmwm/CRABServer) 
[CRABClient](https://github.com/dmwm/CRABClient) and [WmAgentScript](https://github.com/CMSCompOps/WmAgentScripts)

If you are a developer, this should help you get on track to start making changes to the code but you must also checkout the [developers tutorials for DMWM](https://cms-http-group.web.cern.ch/cms-http-group/tutorials/index.html). Finally, there is no better documentation than the code itself if you want to work with the project, you'll likely spend many hours just going through it even after reading this.

If you are a non-developer, this will give you basic overview on WMAgent System.

## Workflow Management System Overview

The following pages contained detailed information about the different projects and how they work.

### [[WM Overview | WMOverview]]

### [[WMAgent | WMAgent]]

### [[ReqMgr | Request-Manager]]

### [[WorkQueue | WorkQueue]]

### [[WMStats | WMStats]]

## Quick Reference

This section contains special pages which describe a particular phenomenon in the system, usually the information here can be inferred after reading the project pages completely. 

### [[How is the location of data resolved? | Location-Flow]]
### [[Deterministic Pileup | Deterministic-Pileup]]
### [[BigCouch setup | BigCouch-Setup]]

## Development Tutorial
### [[New WMCore member setup | WMCore-new-member-setup]]

### [[How to set up all-in-one test | all-in-one test]]

### [[How to set up reqmgr, workqueue, wmstats in cern vm | cern-vm-setup]]

### [[How to set up unittest env (linux) | setup-wmcore-unittest]]

### [[All about Jenkins and our automated tests | Understanding-Jenkins]]

### [[How to patch production machine | patching-production-machine]]

### [[Injecting, assigning and validating test requests | Injecting,-assigning-and-validating-test-requests]]

## Issue tracking and release procedure

### [[Tagging and Releasing | TaggingAndReleasing]]

### [[Creating issues | create-issues]]

### [[release document | release document]]

## Development Tools and Support

[[DMWM tutorial | https://cms-http-group.web.cern.ch/cms-http-group/tutorials/index.html]]

[[DMWM build document | https://cms-http-group.web.cern.ch/cms-http-group/tutorials/environ/dmwm-build.html]]

[[DMWM deploy document | https://cms-http-group.web.cern.ch/cms-http-group/tutorials/environ/rpm-dev.html]]

## Operation related documents

[[WMAgent deployment script | WMAgent-deployment]]

[[various operation documents | https://twiki.cern.ch/twiki/bin/view/CMSPublic/CompOpsWorkflowTeam]]

[[deployment instruction | https://twiki.cern.ch/twiki/bin/viewauth/CMS/WMAgentDeployment]]

[[workqueue couch db replication procedure | workqueue-couch-db-replication-procedure]]

## ReqMgr2 Transition
### [[ReqMgr2 requirements | reqmgr2-requirements]]
### [[ReqMgr2 APIs | reqmgr2-apis]]

## Python3 Transition
### [[list of things need to be done manually | python3-transition]]


## Trouble shooting
### [[WMAgent/ReqMgr/WorkQueue trouble shooting | trouble shooting]]

## GitHub
### [[Developing against WMCore | Developing-against-WMCore]]
### [[Useful git commands | git-commands]]

## WMAgent Refactoring
### [[Overview | WMAgent-refactoring]]
### [[Implementation | Implementation-WMAgent-Refactoring]]

## WMCore dependencies for other project
### [[library used by other application | Package-dependency-by-application]]

## Unified Porting
### [[Plan | Unified-Porting]]