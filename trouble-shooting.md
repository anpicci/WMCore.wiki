## WMAgent trouble shoot

* Workqueue is not acquiring request: acquired status but not moving to running open status. 
  1. Check WorkQueueManager Component Log.
  2. If the error message is showing json parse error, wq view is corrupted. 
     ```
     ERROR:WorkQueueManagerWMBSFileFeeder:Error in wmbs inject loop: unterminated array starting at position 0:
     ```
     1. shutdown the agent, and shutdown couch server
     2. remove the view from /data1/database/.workqueue_design
     3. start the couch server and rebuild the view by triggering one of the view
        ```
        curl http://localhost:5984/workqueue/_design/WorkQueue/_view/availableByPriority
        ```
     4. If the view rebuild is finished, start the agent. 