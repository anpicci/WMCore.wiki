# Make Web Accessible log (condor.log, condor.err, condor.out)

## Basic Goal (ref [#7224](https://github.com/dmwm/WMCore/issues/7224))

### First step

1. Collect sample logs (5) per each workflow + task + exit code + site for only failed and cool off jobs)
2. Upload to central location (crab cache) so users can access through cmsweb (wmstats?)
3. wmstats job detail view will have the link to the log (whole directory by exit code and site).

### Second step
1. Provide API for search i.e. (by exit code and/or site) 
2. Need to define when can we clean up the logs (after announced?)

## Implementation

### First step

1. Create a new view on WMStatsAgent couchapp which emits 
   'tarstatus, workflow, task, site, exitcode,'
   with reduce function with _count.
   tarstatus will be 1 if tar is created and uploaded.

2. In JobStateMachine/ChangeState.py, whenever failed job occurs check above view.
   If the tarstatus count is less then threshold (5),
   Create the tar and upload to cache area. Then update couch document tarstatus and uploadedURL    

3. We have to have some logic to organize url to store the errors in the same location with same category.

4. Need to handle failure to upload or create tar. (Maybe just ignore).

### Second step

1. Need to gather requirement for identifying query need to search the error.

2. Create the new view in central wmstats according to the requirement

3. Define clean up policy (i.e. keep the log 2 weeks after request are announced)



