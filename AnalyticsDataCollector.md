AnalyticsDataCollector collect snapshot of collective job status and report to WMStats.
* Job summary collected is each request bases. (i.e. number of jobs by request, task, sites)
* Also collects the performance data for collective jobs, summary of CPU usage, Memory usage.
* Data is collected from couch db (AgentStatusWatcher collects information from wmbs - summary by agents not requests) 