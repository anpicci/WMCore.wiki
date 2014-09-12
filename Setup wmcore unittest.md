 Brief Summary (for Linux)

* WMCore unittest requires setting up db, (mysql/oracle and couchdb) other various external library, cherrypy etc. The easiest way getting or required external sources is deploying wmagent rpm from cmsrep.
* This tutorial assumes condor is installed in the testing machine and proper cert is available to submit the jobs and git client. (Some unittest require these to run the unit test - i.e. BossAirt_t package
* Deployment of wmagent rpm is only used for setting up external sources. Actual WMCore code will be checked out from git and linked with symbolic link.
* There is only one library need to be installed separately [nose](http://nose.readthedocs.org/en/latest/). look at section 'installing nose'

# Unittest set up for WMCore

## Get external sources: mysql, couchdb and other python library

### 1. setting up the directory structure. 

   (follows wmagent deployment directory structure - change to your convenient location )

   `$ export ADMIN_DIR=/data/admin/wmagent`

   `$ export DEPLOY_DIR=/data/srv/wmagent`

   `$ export TEST_DIR=/data/wmagent_unittest/`

   `$ mkdir -p $ADMIN_DIR` # for env script.  
    
   `$ mkdir -p $TEST_DIR`
   
### 2. get deployment script

   `$ cd /data`

   `$ git clone git@github.com:dmwm/deployment.git`

   `$ git checkout branch/tag`  (optional if need specific tag or branch)

### 3. Deploy wmagent rpm (example shows 0.9.95b.patch2 version on slc6) 

   (for slc5, use: -A slc5_amd64_gcc461 instead of -A slc6_amd64_gcc481)

   `$ cd /data/deployment`

   `$ ./Deploy -r comp=comp.pre -s prep -A slc6_amd64_gcc481  -t v0.9.95b.patch2 $DEPLOY_DIR wmagent@0.9.95b.patch2`

   `$ ./Deploy -r comp=comp.pre -s sw -A slc6_amd64_gcc481  -t v0.9.95b.patch2 $DEPLOY_DIR wmagent@0.9.95b.patch2`

   `$ ./Deploy -r comp=comp.pre -s post -A slc6_amd64_gcc481  -t v0.9.95b.patch2 $DEPLOY_DIR wmagent@0.9.95b.patch2`

## checkout the source code for your test

   `cd $TEST_DIR`

   `git clone git@github.com:dmwm/WMCore.git`
   
## Setting up environment

### 1. create secrete file (set db password and port)
   
   `$ cd $ADMIN_DIR`

   `$ vi WMAgent.secretes`
       
       type following information (change user/password and port)
       
       MYSQL_USER=devrecoagent
       MYSQL_PASS=passwd
       COUCH_USER=devrecoagent
       COUCH_PASS=passwd
       COUCH_PORT=5994
       COUCH_HOST=131.225.206.104
       GLOBAL_WORKQUEUE_URL=http://devrecoagent:passwd@131.225.206.104:5994/globalwq
       GLOBAL_WORKQUEUE_DBNAME=globalwq
       LOCAL_WORKQUEUE_DBNAME=localwq
       WORKLOAD_SUMMARY_HOSTNAME=131.225.206.104
       WORKLOAD_SUMMARY_PORT=5994
       REQMGR_HOSTNAME=131.225.206.104
       REQMGR_PORT=8687
       WMSTATS_URL=http://devrecoagent:passwd@131.225.206.104:5994/wmstats
       COUCH_CERT_FILE=/data/certs/servicecert.pem
       COUCH_KEY_FILE=/data/certs/servicekey.pem

### 2. set the environment variables

   `$ cd $ADMIN_DIR`

   `$ vi envunittest.sh`
        
        `#change this block according to your directory setting`

        export TEST_SRC=/data/wmcore_uninttest/WMCore/src
        export TEST_SRC_PYTHON=$TEST_SRC/python
        export INSTALL_DIR=/data/srv/wmagent  
        export ADMIN_DIR=/data/admin/wmagent
        export CERT_DIR=/data/certs


        export ORG_SRC_PYTHON=$INSTALL_DIR/current/apps/wmagent/lib/python2.6/site-packages/
        export ORG_SRC_OTHER=$INSTALL_DIR/current/apps/wmagent/data
        export DBSOCK=$INSTALL_DIR/current/install/mysql/logs/mysql.sock

        export DATABASE=mysql://devrecoagent:passwd@localhost/wmcore_unittest
        export COUCHURL=http://devrecoagent:passwd@131.225.206.104:5994

        rm -rf $ORG_SRC_PYTHON/*

        ln -s $TEST_SRC_PYTHON/WMCore/ $ORG_SRC_PYTHON
        ln -s $TEST_SRC_PYTHON/WMComponent/ $ORG_SRC_PYTHON
        ln -s $TEST_SRC_PYTHON/PSetTweaks/ $ORG_SRC_PYTHON
        ln -s $TEST_SRC_PYTHON/WMQuality/ $ORG_SRC_PYTHON

        rm -rf $ORG_SRC_OTHER/*

        ln -s $TEST_SRC/couchapps/ $ORG_SRC_OTHER
        ln -s $TEST_SRC/css/ $ORG_SRC_OTHER
        ln -s $TEST_SRC/html/ $ORG_SRC_OTHER
        ln -s $TEST_SRC/javascript/ $ORG_SRC_OTHER
        ln -s $TEST_SRC/template/ $ORG_SRC_OTHER

        export WMAGENT_SECRETS_LOCATION=$ADMIN_DIR/WMAgent.secrets
        export X509_HOST_CERT=$CERT_DIR/servicecert.pem
        export X509_HOST_KEY=$CERT_DIR/servicekey.pem
        export X509_USER_CERT=$CERT_DIR/servicecert.pem
        export X509_USER_KEY=$CERT_DIR/servicekey.pem

        export install=$INSTALL_DIR/current/install/wmagent
        export config=$INSTALL_DIR/current/config/wmagent
        export manage=$config/manage

        source $INSTALL_DIR/current/apps/wmagent/etc/profile.d/init.sh

        export PYTHONPATH=$TEST_SRC/../test/python:$PYTHONPATH

### 3. install nose (need to be done only one time)
     
      `$ source $ADMIN_DIR/envunittest.sh`
     
      `$ easy_install nose`

## Run the unittest (every thing is set up now, last step for running unittest)
   
### 1. start server and create the db
      
      `$ source $ADMIN_DIR/envunittest.sh`

      `$ manage start-services`

### 2. create unittest mysql db (need to match with the name in envunittest.sh)
       
      `mysql -u devrecoagent -p[passwd] --sock $INSTALL_DIR/current/install/mysql/logs/mysql.sock --exec "create database wmcore_unittest"` 

### 3. run the unittest (sample test for spec which doesn't use db)
      
      `$ cd $TEST_DIR/WMCore/test/python/WMCore_t/WMSpec_t`
      
      `python WMStep_t.py`  

### 4. run the unittest (select all the unit test under the patch to run)

      `python setup.py test --buildBotMode=true --reallyDeleteMyDatabaseAfterEveryTest=true --testCertainPath=test/python/WMCore_t/RequestManager_t/ --testingRoot=test/python`

   

