This wiki will contain kubernetes procedures specific to WMCore central services. However, for full and rich details, please refer to the CMSWEB documentation, e.g.: [CMSWEB k8s cluster](https://cms-http-group.docs.cern.ch/k8s_cluster/)

To execute these steps, you will need to access lxplus8.cern.ch, have the cmsweb k8s configuration file and have privileges to access the namespace you are responsible for. In our case, we require access to the following namespaces:
* `dmwm`: for all of the WMCore central services (ReqMgr2, microservices, etc).
* `tzero`: for Tier0 WMStats
* `couchdb`: still to be commissioned, but it will give access to the CouchDB service.

On what concerns the configuration and secrets files, stored in the [services_config](https://gitlab.cern.ch/cmsweb-k8s/services_config) repository, the map of branches is:
* `prod`: contains configuration and secrets for the production cluster.
* `preprod`: contains configuration and secrets for the testbed cluster.
* `test`: contains configuration and secrets for all of the dev cluster.


# Setting up your environment
You need to:
1. log in to lxplus8.cern.ch
2. load an openstack token with `export OS_TOKEN=$(openstack token issue -c id -f value)`
3. and export the correct cluster configuratoin to KUBECONFIG, e.g. `export KUBECONFIG=/afs/cern.ch/user/a/amaltaro/private/cmsweb/config.cmsweb-k8s-services-testbed`

then you can test whether your environment is okay with the following command, to list all the DMWM pods:
```
kubectl get pods -n dmwm
```


# Updating central services configuration
Complete documentation for this process can be found at [deploy secrets](https://cms-http-group.docs.cern.ch/k8s_cluster/deploy-secrets/).

In short, after setting up your environment, you need to have your configuration changes merged in the `services_config` repository (which you need to contact Imran for). Once configuration changes have been merged in the correct branches, you can proceed with this process.

In lxplus8, go to your private directory - which has better AFS ACL protecting others from accessing these files - and clone the services_config repository (**note** that you might need to use a different directory name):
```
cd ~/private/cmsweb-deploy
git clone https://:@gitlab.cern.ch:8443/cmsweb-k8s/services_config.git
```

Now you need to checkout the correct branch and ensure that your recent changes show up in the repository (**note** that you might need to update the branch name below):
```
git checkout preprod
git log -5 --pretty=oneline --decorate
```

Then you move to your home directory, or anywhere outside of the services_config local repository, and clone `CMSKubernetes` this time.:
```
cd -
git clone https://github.com/dmwm/CMSKubernetes.git && cd kubernetes/cmsweb
```

Finally, you can now execute the following script to push your local up-to-date configuration changes to the k8s cluster:
```
./scripts/deploy-secrets.sh <NAMESPACE> <SERVICE_NAME> <PATH_TO_SERVICES_CONFIG_ROOT_DIRECTORY>
e.g.:
./scripts/deploy-secrets.sh dmwm reqmgr2 /afs/cern.ch/user/a/amaltaro/private/cmsweb-deploy/services_config
```

it will download an application called `sops`, which will be used to decrypted secrets and deploy them into k8s.


Check the logs to see if any error happened, and you can also describe the secrets file for your service with the following command:
```
kubectl describe secret <SECRET_NAME -n <NAMESPACE>
e.g.
kubectl describe secret reqmgr2-secrets -n dmwm
```

if you want to list the secrets names, please run (or change `dmwm` by the namespace you want):
```
kubectl get secrets -n dmwm
```

# Development clusters allocated to the DMWM team
Several DEV clusters have been allocated to the WMCore team, however, we still have to organize and allocate those resources within our team. Kubernetes clusters dedicated to WMCore are:
* cmsweb-test1
* cmsweb-test5
* cmsweb-test8
* cmsweb-test9
* cmsweb-test10


# Deploying WMCore central services with kubernetes

Please refer to this [wiki](https://github.com/dmwm/WMCore/wiki/WMCore-central-services-deployment-k8)
