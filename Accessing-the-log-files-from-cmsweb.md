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

1. Create the table to store exit code and and url for log file (or try to find a way to handle in couch doc agent_job type document
2. In ErrorHanlder when job is failed create the tarball and upload to the crab cache - need to check the upload count in above db.
3. create the view in wmstats db for the search option needed.



