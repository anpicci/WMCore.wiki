# How to drain an agent
1. Mark the agent as in drain mode such that it doesn't pull any new work:

This means the agent won't pull any workqueue elements from global workqueue. It will only process what's already
in the LQ, maximize the site thresholds and try to finish those jobs as soon as possible.

The draining configuration has been moved out of the agents's config.py file to the central couch db, reqmgr auxiliary database. Thus one only need to have the user proxy (or a service certificate) created and run the following curl command (replacing `vocms0999.cern.ch` by the actual host you want to put in drain mode):
```
curl --cert $X509_USER_CERT --key $X509_USER_KEY -X PUT -H "Content-type: application/json" -d '{"UserDrainMode":true}' https://cmsweb.cern.ch/reqmgr2/data/wmagentconfig/vocms0999.cern.ch
```

In case you want to take the agent out of drain, you need to run the same command but instead of setting it to `true`, set it to `false`, e.g.:
```
curl --cert $X509_USER_CERT --key $X509_USER_KEY -X PUT -H "Content-type: application/json" -d '{"UserDrainMode":false}' https://cmsweb.cern.ch/reqmgr2/data/wmagentconfig/vocms0999.cern.ch
```


2. check all the stuck job condition (site is not available, etc) and apply proper procedure. (Alan, could you add what need to be done.

3. check all the workflow is the finished state.(#7493)
   [[Ref|https://twiki.cern.ch/twiki/bin/view/CMSPublic/AgentDraining#Speeding_Up_Draining]]
   1. all the workflow is completed in the agent (no subscription left)
   2. all the blocks are closed.
   3. all the files are injected to PhEDEx
   4. all the files are uploaded to DBS

4. report to WMStats (#7493)

# Speedy draining

## Setting maxRetries to 0
Once an agent goes below 500 jobs in condor, I think the following settings can be applied such that the agent
completes all those jobs as soon as possible.

First, set maxRetries to 0 such that any failures will be terminal and ACDC documents will be created.
In the agent configuration file config/wmagent/config.py, replace this line :

`    config.ErrorHandler.maxRetries = {'default': 3, 'Merge': 4, 'Cleanup': 2, 'LogCollect': 1, 'Harvesting': 2}`

by:

`    config.ErrorHandler.maxRetries = 0`

Now restart ErrorHandler and RetryManager

`    $manage execute-agent wmcoreD --restart --component ErrorHandler,RetryManager`

## Enabling all sites
This has to be applied only when there are very few jobs to run, let's less than 100 jobs in condor.

In order to make these changes, we need to first disable the AgentStatusWatcher component, otherwise it will automatically set sites to their respective
status in SSB (drain, normal, etc) and set the thresholds according. In the agent configuration file config/wmagent/config.py, replace this line:

`    config.AgentStatusWatcher.enabled = True`

by:

`    config.AgentStatusWatcher.enabled = False`

Then restart AgentStatusWatcher

`    $manage execute-agent wmcoreD --restart --component AgentStatusWatcher`

Now we can manually update a couple of tables in the SQL db. Open MariaDB/Oracle prompt with

`    $manage db-prompt wmagent`

and execute the following update statements (it enables ALL sites and set thresholds to a reasonable number): 
```
    UPDATE wmbs_location SET state=(SELECT id from wmbs_location_state where name='Normal') WHERE state!=(SELECT id from wmbs_location_state where name='Normal');
    UPDATE wmbs_location SET running_slots=1000, pending_slots=1000;
    UPDATE rc_threshold SET max_slots=1000, pending_slots=1000;
```