This wiki is meant to describe some aspects of WMAgent that requires a better monitoring, aiming to ease the debugging process. In general, there will be two major tasks (maybe 3...):

1. fetch the necessary information with AgentStatusWatcher component (following a defined polling cycle and keeping in mind the additional load on the agent)
2. publish and make this information retrievable via http
3. work on data visualization (possible in the far future) 

The main idea behind these improvements is to make the agent status (internal queues, database tables, job status, site/task thresholds, component status, etc) information easily accessible (and make the operator/developer life easier).

### How to proceed
A proposal on how to progress on this development would be (Alan's opinion):

1. implement a reasonable part (50%?) of the monitoring points as described below
  1. make this information initially available in the component log (or a json file)
2. publish this information either to LogDB or to HTCondor collector (to condor seems to be easier and better). Still to investigate.
  2. Information needs to be queriable (API) and accessbible via http
3. At this point, stop sending this info to the component log.
4. In the future (> several months ahead), we could work on another service/tool that would make those json data user friendly (graphs, tables, etc) and centralized, hoping to get rid of most of the personal monitoring scripts.

### What to monitor
Most of what will be listed here belong to WMAgent, however there are some other aspects from central Global Queue that would be needed to monitor as well. The initial and most important aspects are listed as:

1. For a given agent, WMBS info for:
  1. number of jobs in WMBS in each state.
  2. number of jobs in WMBS in 'created' status, sorted by job type
    1. BONUS: would be sorting by job priority and site as well
  3. number of jobs in WMBS in 'executing' status, sorted by job type (should be equal to the numbers of jobs in condor)
  4. thesholds for data acquisition from GQ to LQ
  5. thresholds for job creation (LQ to WMBS)
  6. thresholds for job submission (WMBS to condor global pool)
  7. total running and pending thresholds for each site in Drain or Normal status (and their status)
2. For a given agent, WorkQueue info for:
  1. number of local workqueue elements in each state (+ the total number of possible AND unique number of jobs per site)
  2. number of local workqueue_inbox elements in each state (+ the total number of possible AND unique number of jobs per site)
  3. worst workqueue element offenders (single elements that create > 30k jobs) in workqueue_inbox in Acquired or Running status.
  4. BONUS: number of workqueue elements in workqueue and number of jobs sorted by priority
    1. NOTE: the number of jobs retrieved from workqueue elements cannot be taken for granted because it does not count utilitarian jobs nor has a precise number for chained requests.
3. Agent health:
  1. for each registered thread in a Daemon, the current state (running/idle), the time since last successful execution, the time in the current state, the length of the last cycle, and the status of the last cycle (success / failure).
  2. For WorkQueueManager, the # of blocks obtained from GQ and # of blocks obtained by LQ
  3. For JobCreator, the number of jobs created in the last cycle.
  4. For JobSubmitter, the number of jobs submitted in the last cycle.
4. Central Global Queue (job counts are not accurate since they do not count further steps):
  1. for Available workqueue elements:
    1. total number of elements and total number of estimated jobs
    2. number of WQE, estimated number of possible AND unique jobs sorted by team name 
    3. number of WQE, estimated number of possible AND unique jobs sorted by request priority
    4. number of WQE, estimated number of possible AND unique jobs sorted by site
    5. WQE without a common site list (that does not pass the work restrictions)
    6. WQE older than 7 days (or whatever number we decide) 
    7. WQE that create > 30k jobs (or whatever number we decide)
  2. for Acquired workqueue elements
    1. total number of elements and total number of estimated jobs
    2. number of WQE, estimated number of possible AND unique jobs sorted by team name
    3. number of WQE, estimated number of possible AND unique jobs sorted by agent (ChildQueueUrl)
    4. number of WQE, estimated number of possible AND unique jobs sorted by request priority
    5. number of WQE, estimated number of possible AND unique jobs sorted by site
    6. WQE older than 7 days (or whatever the number is)
  3. for Running workqueue elements
    1. total number of elements and total number of estimated jobs
    2. number of WQE, estimated number of possible AND unique jobs sorted by team name
    3. number of WQE, estimated number of possible AND unique jobs sorted by agent (ChildQueueUrl)
    4. number of WQE, estimated number of possible AND unique jobs sorted by request priority

### HTCondor Data Path

One channel the monitoring data is reported is through the HTCondor ClassAd.  The ClassAd is a simple key-expression format (here, we'll use it as key-values) that is slightly more expressive than JSON.  The monitoring data from AgentStatusWatcher will be converted from JSON to ClassAd format, and sent as a part of the schedd ClassAd to the global pool collector.

Once in the collector, the key/values can be queried by various monitoring infrastructure (Ganglia, Kibana, Grafana, ElasticSearch) utilized by the Submit Infrastructure team.

To integrate with HTCondor, `AgentStatusWatcher` will ship with a script that converts the current JSON to ClassAd format, writing the output from JSON.  Periodically, the `condor_schedd` process will call this script in a non-blocking manner.  The schedd will take the output ClassAd, merge it with its internal ClassAd, and send the merged version in the next update.
