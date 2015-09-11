## WMAgent trouble shoot

* Workqueue is not acquiring request: acquired status but not moving to running open status. 
  1. Check WorkQueueManager Component Log.
  2. If the error message is showing json parse error, wq view is corrupted. 
     a. shutdown the agent, and shutdown couch server
     b. remove the view from /data1/database/.workqueue_design
     c. start the couch server and rebuild the view by triggering one of the view
     d. If the view rebuild is finished, start the agent. 