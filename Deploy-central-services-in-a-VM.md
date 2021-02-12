**[DEPRECATED: please refer to [WMCore central services deployment](https://github.com/dmwm/WMCore/wiki/WMCore-central-services-deployment) for an up-to-date documentation]**

## Initial node creation and setup
First you need to create a VM under your personal Openstack project. To accomplish that, please follow the steps 1 and 2 from the HTTP documentation:
https://cms-http-group.web.cern.ch/cms-http-group/tutorials/environ/vm-setup.html

Once logged in in your newly created node, create the following directories:
```
cd /data/
mkdir auth
mkdir auth/wmcore
```

(TO BE CHECKED) you might have to create a secrets file for reqmgr2 and workqueue as well.
Next step is to copy your proxy (or a pair of cert/key service certificate) under data/auth, e.g.:
```
cd /data/auth
mv servicecert.pem dmwm-service-cert.pem
mv servicekey.pem dmwm-service-key.pem
chgrp -R _sw /data/auth
chmod ug=r,o-rwx $(find /data/auth -type f)
chmod u=rwx,g=rx,o-rwx $(find /data/auth -type d) 
```

Last but not least, install some required seeds for the CC7 bootstrap:
`sudo yum install libXcursor libXrandr libXi libXinerama`


## Deployment Automation ##
In order to automate the above process one can use the script suggested in this PR: https://github.com/dmwm/WMCore/pull/10014
It basically repeats all the steps explained in this document, and is having the ability to have the set of patches to be aplied (both WMcore and Deployment patches) provided at the very begging of the execution. One of the positive sides of using this script is the fact that it is a unified tool and all of us would follow the same set of steps in the deplpoyment process which would guarantee problem reproducibility when it comes to issues originating in the deployment process (even during a docker image creation). Here follows the help function to the script with 3 examples of it's usage:

```[tivanov@lxplus771 WMCore]$ deploy/deploy-centralvm.sh -h 

 Usage: deploy-centralvm.sh -d <deployment_tag> -c <central_services_url> [-s reqmgr2ms -r comp.tivanov] [-r  <repository>] [-p  <patches>] [-s  <service_names>] [-l  <component_list>]

   -d  <deployment_tag>   CMSWEB deployment tag used for this deployment
   -b  <deployment_patch> List of PR numbers to be applied to the deployment scripts
                          (in double quotes and space separated e.g. "967 968")
   -r  <repository>       Comp repository to look for the RPMs (defaults to -r comp)
   -p  <patches>          List of PR numbers
                          (in double quotes and space separated e.g. "5906 5934 5922")
   -s  <service_names>    List of service names to be patched
                          (in double quotes and space separated (e.g. "rqmgr2 reqmgr2ms")
   -c  <central_services> Url to central services (e.g. tivanov-unit01.cern.ch)
   -l  <component_list>   List of components to be deployed
                          (in double quotes and space separated e.g. "frontend couchdb reqmgr2")
   -h <help>              Provides help to the current script

 Example: ./deploy-centralvm.sh -d HG2011a -c tivanov-unit01.cern.ch
 Example: ./deploy-centralvm.sh -d HG2011a -b "967" -p "10003" -s reqmgr2ms -r comp.tivanov -c tivanov-unit01.cern.ch
 Example: yes | ./deploy-centralvm.sh -d HG2011a -b "967" -p "10003" -s reqmgr2ms -r comp.tivanov -c tivanov-unit01.cern.ch

```


## Deploying WMCore CMSWEB-services into your own VM
All the procedure described in this section follows the same guidelines recommended by CMSWEB
package deployment.

To get started, we need to know which deployment tag to be used and download it (replace HG1904a by whatever you need):
```
cd /data
(cd /data; git clone git://github.com/dmwm/deployment.git cfg && cd cfg && git reset --hard HG1904a)
```

By default, not all CherryPy threads are enabled, so you also need to to white list your hostname in the config files, e.g. (replace `alancc7-cloud` by your short hostname in the line below):
```
sed -i 's/or HOST.startswith("vocms0127"):/or HOST.startswith("vocms0127") or HOST.startswith("alancc7-cloud"):/g' cfg/{reqmgr2,reqmon,workqueue}/config.py
```

And in case you need to patch the deployment configurations, this is how you can proceed (replace 740 by your patch number):
```
curl https://patch-diff.githubusercontent.com/raw/dmwm/deployment/pull/740.patch | patch -d cfg/ -p 1
```

Deploy the most common WMCore services with the line below:
```
(VER=HG1904a REPO="-r comp=comp" A=/data/cfg/admin; ARCH=slc7_amd64_gcc630;
 cd /data;
 $A/InstallDev -R comp@$VER -A $ARCH -s image -v $VER -a $PWD/auth $REPO -p "admin frontend couchdb reqmgr2 reqmgr2ms workqueue reqmon t0_reqmon acdcserver")
```

if you have RPMs in your private repo, the first line has to be adapted, e.g.:
```
(VER=HG1904a-comp REPO="-r comp=comp.amaltaro" A=/data/cfg/admin; ARCH=slc7_amd64_gcc630;
```

If you want only a specific set of people being able to access your VMs services, you need to:
1. comment out a crontab entry (the mkauthmap one, running every 4min)
2. then you need to edit /data/srv/state/frontend/etc/authmap.json and leave only the DNs that you want

Update the fake service certificate files placed under each service area, e.g.:
```
sudo chmod 660 /data/srv/current/auth/{reqmgr2,workqueue,acdcserver,reqmon,t0_reqmon,reqmgr2ms}/dmwm-service-{cert,key}.pem
sudo cp /data/auth/dmwm-service-cert.pem /data/srv/current/auth/reqmgr2/dmwm-service-cert.pem 
sudo cp /data/auth/dmwm-service-cert.pem /data/srv/current/auth/workqueue/dmwm-service-cert.pem 
sudo cp /data/auth/dmwm-service-cert.pem /data/srv/current/auth/acdcserver/dmwm-service-cert.pem 
sudo cp /data/auth/dmwm-service-cert.pem /data/srv/current/auth/reqmon/dmwm-service-cert.pem 
sudo cp /data/auth/dmwm-service-cert.pem /data/srv/current/auth/t0_reqmon/dmwm-service-cert.pem 
sudo cp /data/auth/dmwm-service-cert.pem /data/srv/current/auth/reqmgr2ms/dmwm-service-cert.pem 
sudo cp /data/auth/dmwm-service-key.pem /data/srv/current/auth/reqmgr2/dmwm-service-key.pem
sudo cp /data/auth/dmwm-service-key.pem /data/srv/current/auth/workqueue/dmwm-service-key.pem
sudo cp /data/auth/dmwm-service-key.pem /data/srv/current/auth/acdcserver/dmwm-service-key.pem
sudo cp /data/auth/dmwm-service-key.pem /data/srv/current/auth/reqmon/dmwm-service-key.pem
sudo cp /data/auth/dmwm-service-key.pem /data/srv/current/auth/t0_reqmon/dmwm-service-key.pem
sudo cp /data/auth/dmwm-service-key.pem /data/srv/current/auth/reqmgr2ms/dmwm-service-key.pem
sudo chmod 440 /data/srv/current/auth/{reqmgr2,workqueue,acdcserver,reqmon,t0_reqmon,reqmgr2ms}/dmwm-service-{cert,key}.pem
```

If patches need to be applied, this is how you can proceed (mind the service you need patching, replace $PR by the pull request number):
```
cd /data/srv/current
wget -nv https://patch-diff.githubusercontent.com/raw/dmwm/WMCore/pull/$PR.patch -O - | patch -d apps/reqmgr2/lib/python2.7/site-packages/ -p 3
```

Make sure there are no services running yet:
```
(A=/data/cfg/admin; cd /data; $A/InstallDev -s status)
```

And start or stop services as you like (if you want to apply it to only one service, do something like start:reqmgr2:
```
(A=/data/cfg/admin; cd /data; $A/InstallDev -s start)
```
*NOTE* (this note is put here temporarily) 

For MicroServices you will need to upload the unified camapign configuration to your machine. The relevant command is as follows (replace the --url with your machine):

```
ssh vocms0192
voms-proxy-init --voms cms
cd /data/srv/wmagent/current
source /data/srv/wmagent/current/apps/wmagent/etc/profile.d/init.sh
python parseUnifiedCampaigns.py --fin=output.json --url=https://cmsweb-k8s-testbed.cern.ch/reqmgr2 --verbose=10 --testcamp
```   



## Cleaning up your VM
Once you don't want these services in your VM anymore, or you want to install a new version of them, you need to properly cleanup the deployment area. Run a command like (replacing alancc7-cloud1.cern.ch by your FQDN):
```
cd /data

([ "$(hostname -f)" = "alancc7-cloud1.cern.ch" ] || exit;
 echo "Deleting...";
 cd /data;
 $PWD/cfg/admin/InstallDev -s stop;
 crontab -r;
 killall python;
 sudo rm -fr [^aceu]* .??* current enabled)
```

## Permissions to create requests and create CouchDB documents
In order to be able to create documents in CouchDB, which means:
* inject new ConfigCache documents (PSet) before actually creating a request; and
* create new WorkQueue Elements from the global workqueue cycle
you need to have one of these permissions:
https://github.com/dmwm/WMCore/blob/master/src/couchapps/WorkQueue/validate_doc_update.js#L16-L18

the same applies to ReqMgr2, which has a slightly wider list though:
https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/ReqMgr/DataStructs/DefaultConfig/PERMISSION_BY_REQUEST_TYPE.py#L9
