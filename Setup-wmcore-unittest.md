 Brief Summary (for Linux)

* WMCore unittest requires setting up db, (mysql/oracle and couchdb) other various external library, cherrypy etc. The easiest way getting or required external sources is deploying wmagent rpm from cmsrep.
* This tutorial assumes condor is installed in the testing machine and proper cert is available to submit the jobs and git client. (Some unittest require these to run the unit test - i.e. BossAirt_t package
* Deployment of wmagent-dev rpm is only used for setting up external sources (including nose). Actual WMCore code will be checked out from git and linked with symbolic link.
* deploy_unittest.sh will do all the work for you. There is no need to deploy anything in advance.

# Set up for WMCore Unittest

### 1. download the script to set up unittests (in the directory you want to set up unittest). You can also change the WMA_TAG inside the script to the WMAgent version you want to deploy.

   `$ curl https://raw.githubusercontent.com/dmwm/WMCore/master/test/deploy/deploy_unittest.sh > deploy_unittest.sh`

   Command below will deploy whatever version specified in the script and update the src to current master head
   
   `$ sh deploy_unittest.sh` 

   Or Alternatively (you can specify version (-v) and git repository (-r) and branch (-b) 

   `$ sh deploy_unittest.sh -v 1.0.7.pre3 -r dmwm -b master`

    If everything goes well it will prompt to set up db password, type 'passwd'

   `$ source env_unittest.sh`

### 2.1 run the unittest (sample test for spec which doesn't use db)
      
   `$ cd $TEST_DIR/WMCore/test/python/WMCore_t/WMSpec_t`
      
   `$ python WMStep_t.py` 

### 2.1 run the unittest (using nose - http://nose.readthedocs.org/en/latest/usage.html)
      
   `$ cd $TEST_DIR/WMCore/test/python/WMCore_t`
      
   `$ nosetests WMSpec_t` 

### 2.2 run the unittest (select all the unit test under the patch to run)
    
   `$ cd $TEST_DIR/WMCore/`

   `$ python setup.py test --buildBotMode=true --reallyDeleteMyDatabaseAfterEveryTest=true --testCertainPath=test/python/WMCore_t/ReqMgr_t/ --testingRoot=test/python`

### 3. shutdown mysql server and couch server
 
   `$ $manage stop-services`

### 4. update the current code base. (Once unittest is set you don't have go through the first step for new update)
     
   Assume everything was set up before. go to the directory initial set  up is made.

   `$ ssh deploy_unittest.sh -u -r dmwm -b master` (-u for update, -r for git repository name, -b for branch name)



   

