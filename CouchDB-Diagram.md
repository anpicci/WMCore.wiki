![couch diagram](https://raw.githubusercontent.com/ticoann/wmcore_doc/master/img/couch.png)

### CMSWEB CouchDB
* reqmgr_workload_cache (P) - request(workflow) data (inserted/updated by reqmgr, updated by GQ, wmagent)
* reqmgr_config_cache (P) - config cache data  which used by request (inserted by McM)
* reqmgr_auxiliary (P) - meta data used in reqmgr (user, cmssw version, etc) (inserted/updated by reqmgr)
* workqueue_inbox (T) - request(workflow) data inserted/updated by workqueue (data pulled down form reqmgr_workload_cache)
* workqueue (T) - request(workflow) data inserted/updated by workqueue (data pulled down form workqueue_inbox and dbs) (partially replicated to and from local workqueue_inbox)
* wmstats (T) - job and agent information (replicated from agents)
* workloadsummary (P) - summary of request (workflow) when it is done (inserted/updated by agents)
* acdcserver (P) - information about failed job/files (inserted/updated by agent)
* wmdatamining (P) - temporal summary of wmstats (inserted/updated by reqmgr)
* t0_request (P) - T0 equivalent of reqmgr_workload_cache 
* tier0_wmstats (T) - T0 equivalent of wmstats
* t0_workloadsummary (P) - T0 equivalent of workloadsummary


### WMAgent CouchDB
* wmagent_jobdump/fwjrs - frame work job report information inserted/updated by agent
* wmagent_jobdump/jobs - job status information inserted/updated by agent
* stat_summary - summary snap shot of wmagent_jobdump/fwjrs inserted/updated by agent
* wmagent_summary - summary inforamtion from wmagent_jobdump/jobs and stat_summary inserted/updated by agent (replicated to wmstats)
* workqueue_inbox - partially replicated from and to global workqueue (updated by agent (WorkQueueManager))
* workqueue - copy of workqueue_inbox (updated by agent (WorkQueueManager))
* alert_soft - error log message inserted by agent (replicated to alertscollector)
* alert_critical - error log message inserted by agent (replicated to alertscollector)

 _in diagram solid line indicates replication, dotted line indicates data flow_
 _(P) - permanent data, (T) - temporary data_


### Couch databases organization in CMSWEB
Our current central CouchDB setup relies on 4 different backends, where each backend has all the databases used in the workload management eco-system. Even though all the backends have all the databases, only a few databases have real data and, that is decided according to the CMSWEB frontend rules.

Full information of CMSWEB services and CouchDB databases can be found in the CMSWEB documentation:
https://gitlab.cern.ch/cms-http-group/doc/blob/master/doc/activity.md

In summary, this is how the databases are organized at this very moment:

| backend | databases |
| ------- | --------- |
| vocms0740 | workqueue, workqueue_inbox |
| vocms0742 | wmdatamining, reqmgr_workload_cache, reqmgr_config_cache, acdcserver, reqmgr_auxiliary |
| vocms0743 | wmstats, workloadsummary, wmstats_logdb |
| vocms0744 | tier0_wmstats, t0_workloadsummary, t0_request, t0_logdb |

When we access the CouchDB Futon interface, the magic happens (possibly making a request for each database, out of _all_dbs) and it shows the data size and amount of documents from the correct databases.