# Overview
The idea is for the Workflow Management and Submission system to be able to dynamically adjust the size of jobs as needed. For example, if we match on a resource with high number of CPUs per node but limited number of jobs  in the batch system (typical HPC case), we should be able to increase the length of many core jobs to use the CPUs as efficiently as possible. This requires being able to materialize the jobs only after the workflow has been matched/assigned to a set of resources, with the job length depending on some inputs defined by in the resource (e.g.: the job length in traditional resources vs HPC resources would be different).

We would like to have the WMAgents think as much as they can at a work unit/package level without thinking in the job level layer. Migrating WMAgent to manage these work units, such that each job in the end can be composed of one or more work units would be a solution.

Also, partial job success needs to handled in the system, returning the non-processed work units back to the system to create other jobs(s). Checkpointing within the CMSSW framework would need to be investigated and used here.
Additionally, we need to think about how StepChain (multiple cmsRuns per job) impacts this process.

## Regarding late materialization

HTCondor has a new feature that allows the late materialization of jobs in the Scheduler to enable submission of very large sets of jobs. More jobs are materialized once the number of idle jobs drops below a threshold, in a similar fashion to DAGMan throttling.

### HTCondor versions supporting this
- HTCondor 8.6.x (current versions on CERN schedds) does not support late materialization.
- HTCondor 8.7.1 supports late materialization, except for condor\_dagman.
- HTCondor >8.7.4 / has condor\_dagman support.

This is becoming part of the new 8.8 stable release branch 

### Documentation
At present, there is no documentation regarding late materialization, but there have been live demos of this functionality during HTCondor Weeks (8.8.0 was released in January, 2019, including this feature, but there is still no documentation of this).

However, the HTCondor github repo has some perl and python-based examples of it. So, it looks like not only condor\_submit but also the python bindings support this feature.

* [Using condor_submit -factory](https://github.com/htcondor/htcondor/blob/5cdf42a43ecd0ce29c5c5b19f4a6c6038a702df1/src/condor_tests/cmd_submit-factory.run)
* [Using late materialization with condor_dagman](https://github.com/htcondor/htcondor/blob/5cdf42a43ecd0ce29c5c5b19f4a6c6038a702df1/src/condor_tests/job_dagman_latemat-A.run)
* [Python bindings example for late materialization](https://github.com/htcondor/htcondor/blob/5cdf42a43ecd0ce29c5c5b19f4a6c6038a702df1/src/condor_tests/job_late_materialize_py.run)

#### Pool Configuration
Schedulers need to include the following in the condor configuration:

```
SCHEDD_ALLOW_LATE_MATERIALIZE = True
SCHEDD_MATERIALIZE_LOG = /path/to/file
SUBMIT_FACTORY_JOBS_BY_DEFAULT = True
```

#### Job submission examples
##### Using condor submit
Using this feature requires a single additional classad in the submit file:
```
# submit.jdl
universe = vanilla
executable = x_sleep.pl
arguments = 3
log = $submitfile.log
notification = never
max_materialize = 4 # Maximum number of materialized jobs in the queue
queue 10
``` 

and the submission is done via
``` $ condor_submit <submit.jdl> -factory ```

##### Using python bindings
Python bindings can be used in the regular way, including the new classad option. E.g.:

```
import classad
import htcondor
sub = htcondor.Submit("""
	universe = vanilla
	executable = x_sleep.pl
	arguments = 3
	notification = never
	max_materialize = 4
	queue 10
	""")

logfile = 'logfile.log'
sub['log'] = logfile

schedd = htcondor.Schedd()
with schedd.transaction() as txn:
	cluster = sub.queue(txn)
```
Note: There also seems to be a `max_idle` option that can replace `max_materialize`.

### Update regarding late materialization status
Multiple Submission Infrastructure test schedds have been upgraded to HTCondor 8.8.1 (including `vocms0263.cern.ch`), which include support for late materialization. After some tests, it looks like this feature doesn't seem to work with the Global Pool though. The reason is described below:

As of March 03 of 2019, late materialization does not support x509 proxy certificates and other features the regular submission mode does (it only works for the simplest job structures, according to developers). There is no defined schedule to complete this work, but the hopes are for it to be completed by the end of the 8.9 series.

- At present, WMAgent uses the [Schedd.SubmitMany()](https://github.com/dmwm/WMCore/blob/ebc076e3a6aeb7b9f556d46bc4e6cc0c94343867/src/python/WMCore/BossAir/Plugins/SimpleCondorPlugin.py#L549-L551), which works with classads directly, so even though this should in principle bypass the x509 proxy issue, `Schedd.SubmitMany()` is not compatible with late materialization and we need `htcondor.Submit()` instead. In his words: "Late materialization is when you send the submit file to the schedd *instead* of the job classads – because creating job classads from a submit description *IS* materialization.".


Update: A fix has been added on github, this will likely be included on 8.9.1 or 8.9.2
A workaround for older versions requires modifying the schedd configuration as followed:

Edit e.g.: /etc/condor/config.d/99_local_tweaks.config, add:

```
use_x509userproxy = False
SYSTEM_SECURE_JOB_ATTRS =
```
Then, x509 classads can be added, e.g:

``` 
# submit.jdl
import classad
import htcondor
sub = htcondor.Submit("""
	universe = vanilla
	executable = test.sh
	arguments = 3
	notification = never
	max_materialize = 4
        +UserLogUseXML = True
        +x509userproxy = "/tmp/x509up_u77409"
        +x509UserProxyEmail = "kenyi.paolo.hurtado.anampa@cern.ch"
        +x509UserProxyExpiration = 1554577789
        +x509UserProxyFirstFQAN = "/cms/Role=NULL/Capability=NULL"
        +x509UserProxyFQAN = "/DC=ch/DC=cern/OU=Organic Units/OU=Users/CN=khurtado/CN=764581/CN=Kenyi Paolo Hurtado Anampa,/cms/Role=NULL/Capability=NULL,/cms/uscms/Role=NULL/Capability=NULL"
        +x509userproxysubject = "/DC=ch/DC=cern/OU=Organic Units/OU=Users/CN=khurtado/CN=764581/CN=Kenyi Paolo Hurtado Anampa"
        +x509UserProxyVOName = "cms"
        +DESIRED_Sites = "T2_US_Nebraska,T2_US_UCSD,T1_US_FNAL,T2_US_Wisconsin,T1_ES_PIC,T2_IT_LegnaroTest,T2_CH_CERN"
        Queue 10
	""")

logfile = "log/logfile-$(Cluster).log"
sub['log'] = logfile

schedd = htcondor.Schedd()
with schedd.transaction() as txn:
	cluster = sub.queue(txn)
        print(cluster)
```
Note `x509userproxy` needs to prepend `+`, so the Schedd doesn't attempt to read its content, but treat it as a common classad insteadn.

We have a [ticket](https://github.com/dmwm/WMCore/issues/9064) to migrate to `htcondor.Submit()` in the agent.
- Migration from SubmitMany() to Submit() has been added (tests pending).
https://github.com/dmwm/WMCore/pull/9133

