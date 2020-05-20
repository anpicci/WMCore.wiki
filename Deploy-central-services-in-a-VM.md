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