 Brief Summary (for Linux)

* WMCore unittest requires setting up db, (mysql/oracle and couchdb) other various external library, cherrypy etc. The easiest way getting or required external sources is deploying wmagent rpm from cmsrep.
* This tutorial assumes condor is installed in the testing machine and proper cert is available to submit the jobs and git client. (Some unittest require these to run the unit test - i.e. BossAirt_t package
* Deployment of wmagent-dev rpm is only used for setting up external sources (including nose). Actual WMCore code will be checked out from git and linked with symbolic link.
* deploy_unittest.sh will do all the work for you. There is no need to deploy anything in advance.

# Set up for WMCore Unittest

### 1. Download script to deploy services
First we need to dowload the script to set up unittests (in the directory you want to set up unittest).

   `$ curl https://raw.githubusercontent.com/dmwm/WMCore/master/test/deploy/deploy_unittest.sh > deploy_unittest.sh`

Command below will deploy whatever version specified in the script and update the src to current master head.
You can also change the WMA_TAG inside the script to the WMAgent version you want to deploy.

   `$ sh deploy_unittest.sh` 

Or Alternatively (you can specify version (-v) and git repository (-r) and branch (-b) 

   `$ sh deploy_unittest.sh -v 1.0.8.pre7 -r dmwm -b master`

If everything goes well it will prompt to set up db password, type 'passwd'

   `$ source env_unittest.sh`

### 2.1 Run a simple unittest
This example test spec which doesn't use db.

   `$ cd $TEST_DIR/WMCore/test/python/WMCore_t/WMSpec_t`

   `$ python WMStep_t.py` 

### 2.1 Run a simple unittest with nose
For more info about nose, see http://nose.readthedocs.org/en/latest/usage.html

   `$ cd $TEST_DIR/WMCore/test/python/WMCore_t`

   `$ nosetests WMSpec_t` 

### 2.1.1 Run a single test with nose

Like above, but say you just want to run the one test you are trying to fix:

   `$ nosetests TaskChain_t.py:TaskChainTests.testMultithreadedTasksTaskChain`

where before the : you have the file name, after the : the class and function names. 


### 2.2 Running several unittests
You can also select all the unit tests under the patch to run.

   `$ cd $TEST_DIR/WMCore/`

   `$ python setup.py test --buildBotMode=true --reallyDeleteMyDatabaseAfterEveryTest=true --testCertainPath=test/python/WMCore_t/ReqMgr_t/ --testingRoot=test/python`

### 2.3 Recovering from a corrupt database

If you screw up the underlying MySQL/MariaDB database, you may need to drop and recreate it:
   `$ mysql -u unittestagent -p --sock $INSTALL_DIR/current/install/mysql/logs/mysql.sock`
and at the DB prompt type  `drop database wmcore_unittest; create database wmcore_unittest;`

### 3. Checking code quality

We use pylint to automatically analyze our code for errors and bad coding practice. We keep our own standards file which allows us to use camel case for variables, etc. To run a report, execute a command like this:

   `$ pylint --rcfile=$TEST_DIR/WMCore/standards/.pylintrc some_python_file_or_directory/`

Most of the codes are self explanatory, but there is more help available for some at http://pylint-messages.wikidot.com/all-codes 

### 4. Shutdown mysql and couch server

   `$ $manage stop-services`

### 5. Update the current code base.
Once unittest is set you don't have go through the first step for new update.
Assume everything was set up before, go to the directory where the initial setup was made.
(-u for update, -r for git repository name, -b for branch name)

   `$ ssh deploy_unittest.sh -u -r dmwm -b master`

### 6. In case your unittests need to access central services:
   In order to contact central services (DBS, PhEDEx, etc), we need to also create a proxy and copy this file into (example):

   `$ cp myproxy.pem $TEST_DIR../certs/servicecert.pem`

   `$ cp myproxy.pem $TEST_DIR../certs/servicekey.pem`

### 7. Setup GitHub access

`$ git remote set-url origin https://GHUSERNAME@github.com/GHUSERNAME/WMCore.git` will setup git so that pushes go to the right place (with password)