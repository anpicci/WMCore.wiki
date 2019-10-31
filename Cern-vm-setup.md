# VM setup
* [Request vm and set cmsweb env](https://cms-http-group.web.cern.ch/cms-http-group/tutorials/environ/vm-setup.html)

# Additional steps after VM setup
## Adding WMAgent DNs for authentication

All Agents connected to this VM need to be added into the database. E.g.: for vocms0192.cern.ch, look into the DN via:

```
[vocms0192]$ openssl x509 -in /data/certs/servicecert.pem -noout -subject
subject= /DC=ch/DC=cern/OU=computers/CN=wmagent/vocms0192.cern.ch
```

Edit the frontend sqlite database on your VM.
```
$ sudo -H -u _sw sqlite3 /data/srv/[deployment-tag]/auth/frontend/users.db
# where [deployment-tag] can be "current" or an explicit tag, e.g.: HG1811a
sqlite> insert into contact values (2, 'Service', 'vocms0192', 'vocms0192', '/DC=ch/DC=cern/OU=computers/CN=wmagent/vocms0192.cern.ch');
sqlite> insert into group_responsibility values (2, 1, 1);
sqlite> insert into group_responsibility values (2, 1, 2);
```

You will also need to add 'dataops', 'reqmgr' into the `user_group` values, as well as `production-operatior`, `admin` into `role` (See [validation details](https://github.com/dmwm/WMCore/blob/1.1.19.pre5/src/couchapps/ReqMgr/validate_doc_update.js#L41-L44)).

```
sqlite> select * from role;
1|bar
sqlite> select * from user_group;
1|foo
sqlite> delete from role where id = 1;
sqlite> delete from user_group where id = 1;
sqlite> insert into user_group values (1,'dataops');
sqlite> insert into user_group values (2,'reqmgr');
sqlite> insert into role values (1,'production-operator');
sqlite> insert into role values (2,'admin');
```

Changes will be picked up after 10 minutes automatically.

## Certificate authentication

If you see SSL authorization issues between your Agent and your VM (as shown below), you need to follow this step in order to add an unencrypted version of your host certificate to all your VM services. You can follow [this link](https://github.com/dmwm/WMCore/wiki/setup-wmcore-unittest#6-in-case-your-unittests-need-to-access-central-services) for instructions on how to create such service certificates.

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
/data/srv/current/auth/t0_reqmon/
/data/srv/current/auth/couchdb/
/data/srv/current/auth/reqmgr2ms/
```

## Need config change to run the specific thread

/data/srv/current/config/reqmon/config.py
/data/srv/current/config/reqmgr2/config.py
/data/srv/current/config/workqueue/config.py

```
add your vm name to any if blocks starts with

if HOST.startswith( 

->
if HOST.startswith("[myvmhostName]"
```