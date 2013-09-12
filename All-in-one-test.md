 Brief Summary (for Linux) : this set up is not complete so submitting request might not work. Need to improve

* This is the set up for quick integration test. This set up is **NOT** providing the same environment as real system.
* It doesn't contain apatch frontend, no authentication.
* reqmgr and workqueue is set as component rather than the cherrypy daemon.
* don't use this set up if you want to test cmsweb application (reqmgr, workqueue, reqmon) use this for agent test
* This tutorial assumes condor is installed in the testing machine and proper cert is available to submit the jobs 

# Setting up all in one agent (wmagent, reqmgr, reqmon, workqueue)

### 1. setting up the directory structure. 

   (follows wmagent deployment directory structure - change to your convenient location )

   `$ export ADMIN_DIR=/data/admin/wmagent`

   `$ export DEPLOY_DIR=/data/srv/wmagent`

   `$ mkdir -p $ADMIN_DIR` # for env script.  
       
### 2. get deployment script

   `$ cd /data`

   `$ git clone git@github.com:dmwm/deployment.git`

   `$ git checkout branch/tag`  (optional if need specific tag or branch)

### 3. Deploy wmagent rpm (example shows 0.9.79 version)

   `$ cd /data/deployment`

   `$ ./Deploy -r comp=comp -s prep -A slc5_amd64_gcc461  -t v0.9.79 $DEPLOY_DIR wmagent@0.9.79`

   `$ ./Deploy -r comp=comp -s sw -A slc5_amd64_gcc461  -t v0.9.79 $DEPLOY_DIR wmagent@0.9.79`

   `$ ./Deploy -r comp=comp -s post -A slc5_amd64_gcc461  -t v0.9.79 $DEPLOY_DIR wmagent@0.9.79`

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

### 2. set the environment script

   `$ cd $ADMIN_DIR`

   `$ vi env.sh`
        
        `#change this block according to your directory setting`

        # Necessary variables
        export WMAGENT_SECRETS_LOCATION=/data/admin/wmagent/WMAgent.secrets.sryu
        export X509_HOST_CERT=/data/certs/servicecert.pem
        export X509_HOST_KEY=/data/certs/servicekey.pem
        export X509_USER_CERT=/data/certs/servicecert.pem 
        export X509_USER_KEY=/data/certs/servicekey.pem

        #Very convenient variables
        export install=/data/srv/wmagent_sryu/current/install/wmagent
        export config=/data/srv/wmagent_sryu/current/config/wmagent
        export manage=$config/manage


## Start components and setting up other thing for request submission.
   
### 1. start server and create the db
      
      `$ source $ADMIN_DIR/env.sh`

      `$ $manage activate-agent`

      `$ $manage activate-reqmgr`
  
      `$ $manage activate-workqueue`

      `$ $manage start-services`
      
      `$ $manage init-agent`

      `$ $manage start-agent`

      `Setting up threshold so you can submit the job`
      `$ $manage execute-agent wmagent-resource-control --add-all-sites --plugin=CondorPlugin`

      `if you change config file manually need to remove init files and start agent again`
      `i.e rm $install/.init; rm $install/../workqueue/.init; rm $install/../reqmgr/.init`

       
### 2. add user and sumbit the request (need to be added)
       
      `python test/data/ReqMgr/reqmgr.py --reqMgrUrl http://cmssrv101.fnal.gov:8687 -f /uscms/home/sryu/cms/GitWMCore/dev-scripts/data/RequestJSONs/LHEStepZeroWithLHE.json -j '{"createRequest" : {"RequestString" : "test_LHE_Files", "RequestPriority" : 1000}}' --createRequest --assignRequests
` 

   

