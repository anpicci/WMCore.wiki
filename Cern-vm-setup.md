# Central Services VM Deployment
* [Request vm and set cmsweb env](https://cms-http-group.web.cern.ch/cms-http-group/tutorials/environ/vm-setup.html)

## Deployment of cmsweb services needed for WMAgent
The following section includes the required commands to run from the link above. Click the link for more detailed information and troubleshooting tips.

### Install dependencies
System based packages required to run some of our central services:
```
[user@your-dev-vm ~]$ sudo yum install libXcursor libXrandr libXi libXinerama
```
and given that we no longer ship a specific OpenSSL library with our services, we need to also ensure openssl packages are available in our VM. So install these if not yet available:
```
[user@your-dev-vm ~]$ openssl openssl-devel openssl-libs
```

### Perform basic cmsweb development vm install
```
[user@your-dev-vm ~]$ mkdir /tmp/foo && cd /tmp/foo
[user@your-dev-vm foo]$ git clone git://github.com/dmwm/deployment.git cfg
[user@your-dev-vm foo]$ cfg/Deploy -t dummy -s post $PWD system/devvm
<snip>
INFO: installation completed sucessfully
[user@your-dev-vm ~]$ cd && rm -rf /tmp/foo
```
This step adds several users and groups and also will add your user to several groups. 

**Make sure to log out and log back in before proceeding!**

### Set up wmcore auth area
```
[user@your-dev-vm ~]$ mkdir -p /data/auth/wmcore
```

You might have to copy your proxy (or a pair of cert/key service certificate) under /data/auth, e.g.:
```
[user@your-dev-vm ~]$ mv servicecert.pem dmwm-service-cert.pem
[user@your-dev-vm ~]$ mv servicekey.pem dmwm-service-key.pem
[user@your-dev-vm ~]$ chgrp -R _sw /data/auth
[user@your-dev-vm ~]$ chmod ug=r,o-rwx $(find /data/auth -type f)
[user@your-dev-vm ~]$ chmod u=rwx,g=rx,o-rwx $(find /data/auth -type d) 
```

### Clone the deployment repo
```
[user@your-dev-vm data]$ (cd /data; git clone git://github.com/dmwm/deployment.git cfg && cd cfg && git reset --hard <cmsweb tag>)
```
### Install cmsweb services
This step will install the central services need to test WMAgent: admin, frontend, couchdb, reqmgr2, workqueue 
reqmon and acdcserver. Others might be needed based on your use case.
```
[user@your-dev-vm data]$ (VER=<cmsweb tag> REPO="-r comp=comp" A=/data/cfg/admin; ARCH=slc7_amd64_gcc630;  cd /data;  $A/InstallDev -R comp@$VER -A $ARCH -s image -v $VER -a $PWD/auth $REPO -p "admin frontend couchdb reqmgr2 reqmgr2ms workqueue reqmon acdcserver")
```

# Additional steps after VM setup
## Adding WMAgent DNs for authentication
This is automatically done by CRIC now, but if you want to limit who can access central services deployed on your VM, you need to edit this file:
```
/data/srv/state/frontend/etc/authmap.json
```
and leave only the DN entries that you want to be allowed to send HTTP requests to your services. Note that there must be one and only one DN entry per line.

## Certificate authentication

If you see SSL authorization issues between your Agent and your VM (as shown below), you need to follow this step in order to add an unencrypted version of your host certificate to all your VM services. You can follow [this link](https://github.com/dmwm/WMCore/wiki/setup-wmcore-unittest#6-in-case-your-unittests-need-to-access-central-services) for instructions on how to create such service certificates. It is probably better (and safer) to just create a proxy and copy it to the location.

```
WARNING:root:Http request failed, retrying once again..
[07/Dec/2018:23:55:04]  SERVER OTHER ERROR ssl.SSLError 241537094a833a156b6bb10c78b9e82b ([SSL] PEM lib (_ssl.c:2709))
INFO:cherrypy.error:[07/Dec/2018:23:55:04]  SERVER OTHER ERROR ssl.SSLError 241537094a833a156b6bb10c78b9e82b ([SSL] PEM lib (_ssl.c:2709))
[07/Dec/2018:23:55:04]    Traceback (most recent call last):
INFO:cherrypy.error:[07/Dec/2018:23:55:04]    Traceback (most recent call last):
INFO:cherrypy.error:[07/Dec/2018:23:55:35]        context.load_cert_chain(cert_file, key_file)
[07/Dec/2018:23:55:35]    SSLError: [SSL] PEM lib (_ssl.c:2709)
INFO:cherrypy.error:[07/Dec/2018:23:55:35]    SSLError: [SSL] PEM lib (_ssl.c:2709)
[07/Dec/2018:23:55:35] kwmcore.cern.ch 127.0.0.1 "GET /reqmgr2/data/about HTTP/1.1" 500 Internal Server Error [data: 338 in 743 out 29575 us ] [auth: OK "" "" ] [ref: "" "ServerMonitor/2.0" ]
INFO:cherrypy.access:[07/Dec/2018:23:55:35] kwmcore.cern.ch 127.0.0.1 "GET /reqmgr2/data/about HTTP/1.1" 500 Internal Server Error [data: 338 in 743 out 29575 us ] [auth: OK "" "" ] [ref: "" "ServerMonitor/2.0" ]
```

Copy your host cert and key as: `dmwm-service-cert.pem` and `dmwm-service-key.pem` with `_sw:_config` ownership inside

```
/data/srv/current/auth/workqueue/
/data/srv/current/auth/reqmgr2/
/data/srv/current/auth/reqmon/
/data/srv/current/auth/couchdb/
/data/srv/current/auth/reqmgr2ms/
```

One can use a simple script to copy a valid proxy to these required certificate locations.
```
$ cat ~/cert_copy.sh 
export X509_USER_PROXY=/data/user/myproxy.pem
voms-proxy-init -voms cms -hours 96
sudo chmod 660 /data/srv/current/auth/{reqmgr2,workqueue,acdcserver,reqmon,reqmgr2ms}/dmwm-service-{cert,key}.pem
sudo cp /data/auth/dmwm-service-cert.pem /data/srv/current/auth/reqmgr2/dmwm-service-cert.pem 
sudo cp /data/auth/dmwm-service-cert.pem /data/srv/current/auth/workqueue/dmwm-service-cert.pem 
sudo cp /data/auth/dmwm-service-cert.pem /data/srv/current/auth/acdcserver/dmwm-service-cert.pem 
sudo cp /data/auth/dmwm-service-cert.pem /data/srv/current/auth/reqmon/dmwm-service-cert.pem 
sudo cp /data/auth/dmwm-service-cert.pem /data/srv/current/auth/reqmgr2ms/dmwm-service-cert.pem 
sudo cp /data/auth/dmwm-service-key.pem /data/srv/current/auth/reqmgr2/dmwm-service-key.pem
sudo cp /data/auth/dmwm-service-key.pem /data/srv/current/auth/workqueue/dmwm-service-key.pem
sudo cp /data/auth/dmwm-service-key.pem /data/srv/current/auth/acdcserver/dmwm-service-key.pem
sudo cp /data/auth/dmwm-service-key.pem /data/srv/current/auth/reqmon/dmwm-service-key.pem
sudo cp /data/auth/dmwm-service-key.pem /data/srv/current/auth/reqmgr2ms/dmwm-service-key.pem
sudo chmod 440 /data/srv/current/auth/{reqmgr2,workqueue,acdcserver,reqmon,reqmgr2ms}/dmwm-service-{cert,key}.pem
sudo chmod 400 /data/srv/current/auth/{workqueue,reqmgr2ms}/dmwm-service-key.pem
sudo chown _reqmgr2ms:_config /data/srv/current/auth/reqmgr2ms/dmwm-service-key.pem
sudo chown _workqueue:_config /data/srv/current/auth/workqueue/dmwm-service-key.pem
```

## Configuration changes needed to run reqmgr2, wmstats and workqueue threads.
If you don't change this, only your agent will show up under the "agent info" tab in wmstats. You should see "global_workqueue", "reqmgr2", "wmstats" and any test agents you have deployed under that tab.

```
# For each of these config files:
/data/srv/current/config/reqmon/config.py
/data/srv/current/config/reqmgr2/config.py
/data/srv/current/config/workqueue/config.py

# Add your vm name to any if blocks starts with
if HOST.startswith( 

->
if HOST.startswith("your-dev-vm")

```

# Manage your services via manage script
Here are a few commands that you can use to manage your central services:
```
(A=/data/cfg/admin; cd /data; $A/InstallDev -s status)
(A=/data/cfg/admin; cd /data; $A/InstallDev -s start)
(A=/data/cfg/admin; cd /data; $A/InstallDev -s stop)
```
or if you want to perform an action on only one of them, you can execute something like (change reqmgr2 by the service you want to act on):
```
(A=/data/cfg/admin; cd /data; $A/InstallDev -s stop:reqmgr2)
```

# Remove central services from VM
This step stops all CMS services running on your VM, kills any python application that is left, and remove all CMSWEB related data (make sure to update your dev vm node name in the first line):
```
([ "$(hostname -f)" = "your-dev-vm.cern.ch" ] || exit;
 echo "Deleting...";
 cd /data/;
 $PWD/cfg/admin/InstallDev -s stop;
 crontab -r;
 killall python;
 cd srv;
 sudo rm -fr current state auth logs HG* enabled .??*)

and this to make sure ServerMonitor is completely shutdown as well:
ps auxww | grep ServerMonitor | awk '{print $2}' | xargs sudo kill -9
```
