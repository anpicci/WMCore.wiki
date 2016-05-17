## Overview: How a request is pull down to agent?

This quick reference page describes how the request is propagated through Global Queue, Local Queue and WMAgent

### Base Information
There are two status mentioned in document. (request status is different from WorkQueue element status)

Request status (starts with lower case) is the collection of WQE (workqueue elements) status (starts with upper case).

DB stated here are all couchdbs (_reqmgr_workload_cache_, _workqueue_, _workqueue_inbox_).

Both workqueue (GQ, LQ) each contains two dbs (_workqueue_inbox_ and _workqueue_)

Site threshold is getting from SSB. (Code is [here](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMComponent/AgentStatusWatcher/ResourceControlUpdater.py#L143))

Pending threshold is defined by percentage of available slots. (Code is [here](https://github.com/dmwm/WMCore/blob/master/src/python/WMComponent/AgentStatusWatcher/ResourceControlUpdater.py#L249))

### From ReqMgr to GQ

calling [queueNewRequest()](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMCore/WorkQueue/WorkQueueReqMgrInterface.py#L73)

1. GQ pulls "assigned" request from reqmgr db. (_reqmgr_workload_cache_ couchdb)
2. Populate _workqueue_inbox_ db with request. (WQE in _workqueue_inbox_ is in "Negotiating" status)
3. Split requests by blocks from _workqueue_inbox_ and insert to _workqueue_ db (WQE is in "Available" status)
4. Update WQE in _workqueue_inbox_ db to "Acquired" status and in turn change the request status in reqmgr db to "acquired"

There is no specific restiction for populating GQ. If GQ is not populated, most like team is not set for the request. After GQ is populated the status of request should change to "acquired" and GQE status is "Acquired" for _workqueue_inbox_ and "Available" for _workqueue_
 
#### code reference

step 1-4 done by [queueWork()](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMCore/WorkQueue/WorkQueue.py#L595)

step 3 done by [processInboundWork()](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMCore/WorkQueue/WorkQueue.py#L1012) - called in [queueWork()](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMCore/WorkQueue/WorkQueue.py#L630)

### From GQ to LQ

calling [pullWork() 1-4](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMComponent/WorkQueueManager/WorkQueueManagerWorkPoller.py#L42) / [processWork() 5](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMComponent/WorkQueueManager/WorkQueueManagerWorkPoller.py#L77)

1. Gets the resource information from wmbs resource db. 
   * slots are counted as pending + running slots for each site (don't subtract running jobs)
   * drain site is excluded
2. Pulls available elements from GQ and match with the resources
   * randomly select the site from sites returned from step 1 above, then  
   * check the site whitelist/blacklist with input block location and pile up data location (also xrootd option)
   * sort WQE by priority check whether given site has empty slots (by counting only jobs with higher or same priority as WQE) - This means higher priority WQE will gets matched first also if it has the same priority, request created first matches first.
3. If there is a match, updates GQE with LQ address and set GQE status to "Negotiating"
4. Replication is set to replicate the data from GQ. (GQE with LQ address will be replicated to LQ _workqueue_inbox_), This means all LQE in _workqueue_inbox_ have exactly identical elements (including id) in GQ _workqueue_ db. But # of GQE > # of LQE.
5. split work from LQ _workqueue_inbox_ to _workqueue_ (set WQE status in _workqueue_ to "Available"). Elements in _workqueue_inbox_ and _workqueue_ are identical except the status

At this point, GQE status in  _workqueue_inbox_ and _workqueue_  status changed to "Acquired"
and WQE status in _workqueue_inbox_ and _workqueue_ are "Acquired" and "Available" respectfully

#### code reference

step 1-3 done by [pullWork()](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMCore/WorkQueue/WorkQueue.py#L717)

step 1 done by [freeSlots()](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMCore/WorkQueue/WMBSHelper.py#L122)

step 2 done by [avaiableWork()](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMCore/WorkQueue/WorkQueueBackend.py#L317)

step 4 is set by [replication in AgentStatusWatcher](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMComponent/AgentStatusWatcher/AgentStatusPoller.py#L57)

step 5 done by [processInboundWork()](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMCore/WorkQueue/WorkQueue.py#L1012) - called in [queueWork()](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMCore/WorkQueue/WorkQueue.py#L630)

### From LQ to WMBS

calling [getWorks()](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMComponent/WorkQueueManager/WorkQueueManagerWMBSFileFeeder.py#L53)

1. Gets the resource information from wmbs resource db. 
   * slots are counted as pending + running slots for each site but subtract running jobs
   * include even for drain site 
2. Pulls available elements from LQ and match with the resources
   * randomly select the site from site from 1 then  
   * check the site whitelist/blacklist with input block location and pile up data location (also xrootd option)
   * sort WQE by priority check whether given site has empty slots (by counting only jobs with higher or same priority as WQE) - This means higher priority WQE will gets matched first also if it has the same priority, request created first matches first.
3. Creates wmbs subscription.

At this point LQE status in _workqueue_ db set to "Running" and propagate to all the GQ db (_workqueue_ and _workqueue_inbox_)  - To do: couldn't find the code doing this yet.

#### code reference

step 1-3 done by [getWork()](https://github.com/dmwm/WMCore/blob/1.0.16/src/python/WMCore/WorkQueue/WorkQueue.py#L326)

### Input data (block) location update

Both GQE and LQE locations are updated periodically from cronjob and WorkQueueManager respectfully using PhEDEx block replica call.  (Only "Available" WQE locations are updated) So if data is copied in new location after request is assigned it will still update locations for "Available" WQE.


### Dataflow diagram

![Dataflow Diagram](https://raw.githubusercontent.com/ticoann/WMCore/add_doc/document/Dataflow_diagram.png)