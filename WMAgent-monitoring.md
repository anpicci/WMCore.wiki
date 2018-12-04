This wiki describes which information is monitored in each WMAgent node, which ends up in WMStats (agentInfo couch view) and which is also pushed to the MonIT infrastructure, with a different data structure between them to ease data aggregation and visualisation in Kibana/Graphana.

This information is collected by the AgentStatusPoller component every 5 minutes:
https://github.com/dmwm/WMCore/blob/master/src/python/WMComponent/AgentStatusWatcher/AgentStatusPoller.py

The data monitored in each agent can be classified in 5 groups:
* priority-wise information
* site-wise information
* work-wise information
* agent general information
* agent health information

## What is monitored and published to WMStats
The agent is collecting different information from different data sources, like data coming from the local Couch databases, data that comes from the resource control, or data coming from the WMBS tables, and also data collected from the BossAir tables.

The monitoring metrics made available by the agent are:
* **workers**: lists every single worker thread registered in the local database, publishing the following parameters:
  * _**name**_: name of the worker thread.
  * _**state**_: the current state of the worker thread (Running means everything is fine).
  * _**cycle_time**_: contains the time spent by the worker thread to run its last cycle (in seconds).
  * _**poll_interval**_: contains the polling cycle of the worker thread (in seconds), meaning the thread algorithm is run every X seconds after the previous cycle has completed.
  * _**last_updated**_: the last time there was a heartbeat for this worker thread. Keep in mind the thread doesn't have any heartbeat while it's running its algorithm code.

* **LocalWQ_INFO/uniqueJobsPerSite**: it reports the amount of unique jobs and workqueue elements for LQE in one of the following status: Available and Acquired, considering data locality constraints and evenly distributing the amount of jobs among the final list of possible sites. E.g., a workflow containing 1 single LQE with 500 jobs and assigned to FNAL and CERN, would be reported as 250 jobs/1 LQE for FNAL and 250 jobs/1 LQE for CERN too.
* **LocalWQ_INFO/possibleJobsPerSite**: it reports the amount of possible jobs and workqueue elements for LQE in one of the following status: Available and Acquired, considering data locality constraints and assuming the whole SiteWhitelist-SiteBlacklist could run all those jobs. Data is grouped by status and site. E.g., a workflow containing 1 single LQE with 500 jobs and assigned to FNAL and CERN, would be reported as 500 jobs/1 LQE for FNAL and 500 jobs/1 LQE for CERN too.
* **LocalWQ_INFO/workByStatusAndPriority**: lists the amount of work in each LQE status and their priority, including all possible WorkQueue Element statuses.
* **LocalWQ_INFO/workByStatus**: lists the amount of work in each LQE status, including all possible WorkQueue Element statuses.
* **LocalWQ_INFO/total_query_time**: time spent (in secs) querying the local WorkQueue databases (which possibly includes the workqueue_inbox too).


* **WMBS_INFO/wmbsCreatedTypeCount**: contains the total amount of jobs in the agent grouped by the job type.
* **WMBS_INFO/wmbsExecutingTypeCount**: lists the amount of WMBS jobs in the *executing* state grouped by the job type.
* **WMBS_INFO/sitePendCountByPrio**: lists all the sites available in the current agent database, listing the amount of jobs grouped by their priority.
* **WMBS_INFO/wmbsCountByState**: lists the amount of jobs in each WMBS job state.
* **WMBS_INFO/activeRunJobByStatus**: lists the amount BossAir jobs that are still *active* (status=1) grouped by the schedd status name (all schedd statuses are published, even if there are no jobs in that status).
* **WMBS_INFO/completeRunJobByStatus**: lists the amount BossAir jobs that are *completed* (status=0) grouped by the schedd status name (all schedd statuses are published, even if there are no jobs in that status).
* **WMBS_INFO/thresholds**: lists all the sites available in the current agent database, providing their state, their site-wide running and pending thresholds (in terms of jobs) in the local database.
* **WMBS_INFO/thresholdsGQ2LQ**: contains the site thresholds for job creation (as defined by the function freeSlots(minusRunning=True)). These are the thresholds used for pulling work from the global workqueue (respecting other constraints like QueueDepth, agent status, schedd status, work priority, etc)
* **WMBS_INFO/total_query_time**: time spent (in secs) querying the local WMBS/BossAir tables.

* and the basic information collected for any WMCore service, like:
  * _**agent_url**_: contains the FQDN of the host
  * _**agent_version**_: contains the WMAgent version being used
  * _**agent_team**_: the team name to which the agent is connected to.
  * _**status**_: it can be either "ok" to say everything is fine; "warning" to report non-critical issues; and "error" reporting components misbehaving or down.
  * _**drain_mode**_: shows whether the agent is in drain mode or not.
  * _**down_components**_: contains a list of worker threads that are having problems (or empty list if everything is fine)
  * _**down_component_detail**_: contains the last 50 lines of the components log, which theoretically shall have the error/exception.
  * _**data_last_update**_: last time this monitoring information was collected and pushed to WMStats
  * _**data_error**_: I don't know what it is!!!
  * _**disk_warning**_: empty list if everything is fine, otherwise it reports the partition which is above 85% filled.


## What is monitored and published to MonIT
The monitoring information posted to the MonIT systems are actually coming from the same metrics that are posted to WMStats, so we'll reference those metric names here as well such that you can check their description above.
This wiki will also show a sample of each of those documents posted to AMQ/Elastic Search such that it becomes easier to look them up in ES via Kibana/Graphana. Every single document posted to MonIT has the following key/value pairs in addition to the payload:
```
{"agent_url": "global_workqueue",
 "timestamp": 12345}
```

where _timestamp_ is set just before uploading the documents to AMQ (note timestamp is placed under data.metadata by the AMQ client). The actual monitoring data is always available under **data.payload.**, so an example ES query for a Global WorkQueue metric would be:
```
data.payload.agent_url:global_workqueue AND data.payload.type:work_info
```

* **workByStatus**: represented by _work_info_ document _type_. A single document per status is created every cycle, regardless whether there are any workflows within that status or not.
```
 "payload": {
        "agent_url": "global_workqueue",
        "type": "work_info",
        "status": "Acquired",
        "max_jobs_elem": 0,
        "sum_jobs": 0,
        "num_elem": 0
      }
```
* **workByStatusAndPriority**: represented by _work_prio_status_ document _type_. Creates a document for each combination of status AND priority every cycle. Status without any workflows (Priority data) will be skipped.
```
 "payload": {
        "agent_url": "global_workqueue",
        "type": "work_prio_status",
        "status": "Available",
        "max_jobs_elem": 125,
        "sum_jobs": 135,
        "num_elem": 2,
        "priority": 316000
      }
```
* **workByAgentAndStatus**: represented by _work_agent_status_ document _type_. Creates a document for each combination of status AND agent_name every cycle. If the system does not have any work on those 3 statuses, this metric is not pushed to MonIT.
```
 "payload": {
        "agent_url": "global_workqueue",
        "type": "work_agent_status"
        "status": "Available",
        "agent_name": "AgentNotDefined",
        "sum_jobs": 880,
        "num_elem": 34,
        "max_jobs_elem": 220
      }
```
* **workByAgentAndPriority**: represented by _work_agent_prio_ document _type_. Creates a document for each combination of agent_name (defaults to AgentNotDefined) AND priority every cycle. If the system does not have any work on those 3 statuses, this metric is not pushed to MonIT.
```
 "payload": {
        "agent_url": "global_workqueue",
        "type": "work_agent_prio",
        "max_jobs_elem": 42,
        "agent_name": "AgentNotDefined",
        "sum_jobs": 75,
        "num_elem": 3,
        "priority": 170000
      }
```
* **uniqueJobsPerSite**: represented by _work_site_unique_ document _type_. Creates a document for each combination of status AND site_name every cycle. If the system does not have any work on those 3 statuses, this metric is not pushed to MonIT.
```
 "payload": {
        "agent_url": "global_workqueue",
        "type": "work_site_unique",
        "status": "Available",
        "site_name": "T1_US_FNAL",
        "sum_jobs": 419,
        "num_elem": 13
      }
```
* **possibleJobsPerSite**: represented by _work_site_possible_ document _type_. Creates a document for each combination of status AND site_name every cycle. If the system does not have any work on those 3 statuses, this metric is not pushed to MonIT.
```
 "payload": {
        "agent_url": "global_workqueue",
        "type": "work_site_possible",
        "status": "Available",
        "site_name": "T2_CH_CERN",
        "sum_jobs": 824,
        "num_elem": 31
      }
```
* **uniqueJobsPerSiteAAA**: represented by _work_site_uniqueAAA_ document _type_. Creates a document for each combination of status AND site_name every cycle. If the system does not have any work on those 3 statuses, this metric is not pushed to MonIT.
```
 "payload": {
        "agent_url": "global_workqueue",
        "type": "work_site_uniqueAAA",
        "status": "Available",
        "site_name": "T1_US_FNAL",
        "sum_jobs": 437,
        "num_elem": 31
      }
```
* **possibleJobsPerSiteAAA**: represented by _work_site_possibleAAA_ document _type_. Creates a document for each combination of status AND site_name every cycle. If the system does not have any work on those 3 statuses, this metric is not pushed to MonIT.
```
 "payload": {
        "agent_url": "global_workqueue",
        "type": "work_site_possibleAAA",
        "status": "Available",
        "site_name": "T3_US_NERSC",
        "sum_jobs": 15,
        "num_elem": 1
      }
```
* basic Global WorkQueue information (as described for WMStats) is not currently posted to MonIT.