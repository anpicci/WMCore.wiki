This page describes the different status for a job in WMAgent

## State transitions

![State diagram not displayed](https://raw.githubusercontent.com/dmwm/WMCore/master/doc/wmcore/JobStateTransition.png)

### Precondition

WorkQueueManager pull down the files from DBS (in case that there is input files) or create the fake files and feed to WMBS. Files grouped as fileset and associate to subscription which organized by same task, location, splitting algorithm)

BossAir is the db for batch system status. (sub status of jobs submitted to batch system. i.e. condor) 

## States

### new

When JobCreator create jobs using selected splitting algorithm,  jobs are set to new state.

### created

JobCreator organize the jobs by group and set the states to created

### executing

JobSubmitter picks up the jobs created and submit the jobs to batch systme change to executing.
This state contains multiple sub states in batch system. Those sub states map to "Pending", "Running", "Complete", "Error" which is tracked by JobStatusLite.

### complete

JobTracker collect job status information from BossAir db which is updated by JobStatusLite and set the state to complete or jobfailed (for "Error" status for BossAir with no job report).

### success

JobAccountant polls the completed jobs and parse framework job report to determine the jobs' state.
Then it moves the jobs to success or jobfailed

### jobfailed

JobAccount move the complete job to jobfailed state to if the framework job report indicates failure.
In specific condition described in complete section, Jobtracker also move the state to jobfailed.