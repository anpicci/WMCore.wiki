This wiki will contain kubernetes procedures specific to WMCore central services. However, for full and rich details, please refer to the CMSWEB documentation, e.g.: [CMSWEB k8s cluster](https://cms-http-group.docs.cern.ch/k8s_cluster/)

To execute these steps, you will need to access lxplus8.cern.ch, have the cmsweb k8s configuration file and have privileges to access the namespace you are responsible for. In our case, we require access to the following namespaces:
* `dmwm`: for all of the WMCore central services (ReqMgr2, microservices, etc).
* `tzero`: for Tier0 WMStats
* `couchdb`: still to be commissioned, but it will give access to the CouchDB service.

On what concerns the configuration and secrets files, stored in the [services_config](https://gitlab.cern.ch/cmsweb-k8s/services_config) repository, the map of branches is:
* `prod`: contains configuration and secrets for the production cluster.
* `preprod`: contains configuration and secrets for the testbed cluster.
* `test`: contains configuration and secrets for all of the dev cluster.


# List of services and images that need to be provided from WMCore

A current list of services - and docker images - that need to be provided from the WMCore project is:
```
reqmgr2
workqueue
reqmon
t0_reqmon
reqmgr2ms-transferor
reqmgr2ms-monitor
reqmgr2ms-output
reqmgr2ms-rulecleaner
reqmgr2ms-unmerged
```

It's quite possible that this list will eventually become outdated, so please be mindful with that.

# Development clusters allocated to the DMWM team
Several DEV clusters have been allocated to the WMCore team, however, we still have to organize and allocate those resources within our team. Kubernetes clusters dedicated to WMCore are:

| Cluster name | Developer |
| ------------ | --------- |
| cmsweb-test1 | Todor |
| cmsweb-test5 | Kenyi |
| cmsweb-test8 | Erik |
| cmsweb-test9 | Alan |
| cmsweb-test10 | Valentin |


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

In lxplus8, go to your private directory - one that has restricted AFS ACL - and clone the services_config repository (**note** that you might need to use a different directory name):
```
cd $HOME/private/cmsweb-deploy
git clone https://:@gitlab.cern.ch:8443/cmsweb-k8s/services_config.git
```

Now you need to checkout the correct branch and ensure that your recent changes show up in your remote (**note** that you might need to update the branch name below):
```
git checkout preprod
git log -5 --pretty=oneline --decorate
```

Then you move to your home directory, or anywhere outside of the services_config local repository, and clone `CMSKubernetes` this time.:
```
cd $HOME
git clone https://github.com/dmwm/CMSKubernetes.git && cd kubernetes/cmsweb
```

Finally, you can now execute the following script to push your local up-to-date configuration changes to the k8s cluster:
```
./scripts/deploy-secrets.sh <NAMESPACE> <SERVICE_NAME> <PATH_TO_SERVICES_CONFIG_ROOT_DIRECTORY>
e.g.:
./scripts/deploy-secrets.sh dmwm reqmgr2 $HOME/private/cmsweb-deploy/services_config
./scripts/deploy-secrets.sh dmwm rucio $HOME/private/cmsweb-deploy/services_config  # for rucio-secrets
```

it will download an application called `sops`, which will be used to decrypted secrets and deploy them into k8s.


Check the logs to see if any error was hit. You can also describe the secrets file for your service with the following command:
```
kubectl describe secret <SECRET_NAME -n <NAMESPACE>
e.g.
kubectl describe secret reqmgr2-secrets -n dmwm
```

if you want to list the secrets names, please run (or change `dmwm` by the namespace you want):
```
kubectl get secrets -n dmwm
```

or yet, if you want to list the content of a given secrets, you can run the command below (where you need to update the secret and the k8s namespace name):
```
kubectl get secret rucio-secrets -n dmwm -o go-template='{{range $k,$v := .data}}{{printf "%s: " $k}}{{if not $v}}{{$v}}{{else}}{{$v | base64decode}}{{end}}{{"\n"}}{{end}}'
```

# Deploying WMCore central services with kubernetes

Please refer to this [wiki](https://github.com/dmwm/WMCore/wiki/WMCore-central-services-deployment-k8)

# Deploying CouchDB in cmsweb-testX kubernetes cluster

These steps are specific to CouchDB deployment in Kubernetes, which for the moment is only performed for the **dev** environment, while testbed and production remain in dedicated VMs and based on RPM deployment.

Note that two different CouchDB images have been created (bringing in a different stack):
* `registry.cern.ch/cmsweb/couchdb:3.2.2-v2`: this is based on our RPM procedure, thus bringing in all the dependencies defined in cmsdist (image size of 3.7GB).
* `registry.cern.ch/cmsweb/couchdb:3.2.2-v4`: vanilla Debian-based CouchDB image (bringing in Erlang 23.3.4.14 and SpiderMonkey 78).

To start this deployment, you need to first ssh to lxplus8 and export a token with:
```
export OS_TOKEN=$(openstack token issue -c id -f value)
```

Next you need to setup your test cluster configuration file (make sure to update the path and testXXX file below):
```
export KUBECONFIG=$HOME/private/cmsweb/config.cmsweb-testXXX
```

List the available namespaces in this dev cluster:
```
kubectl get ns
```

if `couchdb` namespace does not exist yet, we will have to create:
```
kubectl create ns couchdb
```
In order to run almost every CMS based service a proper proxy file with robot certificates should be
available to the services. For that, in CMSWEB k8s setup we rely on `/etc/secrets/proxy` file which should
contain valid robot certificate. To create this file we rely on k8s secret. Usually, these secrets are
created by CMSWEB operators, but if your cluster and in your namespace you lack of it you can
take one of the existing `proxy-secrets` from a different cluster and namespace (as they all contain
the same robot certificate).

Here is an example how to fetch content of `proxy-secrets` from the `dmwm` namespace located on testbed or
another testXXX cluster:
```
kubectl -n dmwm get secret proxy-secrets -o jsonpath='{.data.proxy}' | base64 --decode > ~/proxy
```
Please note the name of the secret is `proxy-secrets` while it contains a single file named `proxy`.
You can verify that by using
```
kubectl -n dmwm describe secret proxy-secrets
...
proxy:  10986 bytes
```

Once we fetched the `proxy` file from `proxy-secrets` we can deployed to our cluster as following:
```
kubectl create secret generic proxy-secrets --from-file=$HOME/proxy --dry-run=client -o yaml | kubectl apply -n couchdb -f -
rm -f ~/proxy
```

Now we need to clone the configuration repository to deploy further configuration and secrets (NOTE: you must checkout the proper branch, `test` is used for all our dev clusters):
```
cd $HOME/private
git clone ssh://git@gitlab.cern.ch:7999/cmsweb-k8s/services_config.git && cd services_config && git checkout test
```

and we can finally deploy the remainder CouchDB configuration and secrets with (note that we do not need to deploy hmackey.ini anymore):
```
kubectl create secret generic couchdb-secrets --from-file=$HOME/private/cmsweb-deploy/services_config/couchdb/couch_creds --from-file=$HOME/private/services_config/couchdb/local.ini --dry-run=client -o yaml | kubectl apply --namespace=couchdb -f -
```

But, CMSWEB group provide an alternative approach to deploy collection of files to your k8s cluster namespace.
The tool is called `deploy-secrets.sh` and it is located in CMSKubernetes/kubernetes/cmsweb/scripts area.
To use this script to deploy your couchdb secrets you will use it like this:
```
cd $HOME/CMSKubernetes/kubernetes/cmsweb/
./scripts/deploy-secrets.sh <namespace> <service> <path to configuration files>

# for example to deploy couchdb secret files we perform
./scripts/deploy-secrets.sh couchdb couchdb /<path>/services_config
```
The `deploy-secrets.sh` scripts will take care of how properly decrypt encrypted files if they exist in your service area,
and it will read all files from the service area and create proper secret.

Now that all configuration and secrets are in place, we can proceed with the deployment of the CouchDB service itself. Start cloning the CMSKubernetes repository and then we can run a script to deploy the service:
```
git clone https://github.com/dmwm/CMSKubernetes.git
cd $HOME/CMSKubernetes/kubernetes/cmsweb/
./scripts/deploy-srv.sh couchdb 3.2.2-v4
```

If deployment was successful, you should be able to find a POD running for CouchDB, e.g.:
```
$ kubectl get pods -n couchdb
NAME                       READY   STATUS    RESTARTS   AGE
couchdb-858d54c457-7sk8v   1/1     Running   0          12h
```
# Deploying mongodb for ms-output

[NOTE: with microservices using MongoDBAaS, this step is no longer required]
Until we start using MongoDBaaS for ms-output, ms-output-mongo needs to be deployed in the k8s test clusters.

Since it does not use the standard cmsweb tag, we need to deploy it with the "latest" tag instead.
```
./scripts/deploy-secrets.sh dmwm ms-output-mongo /<path>/services_config
./scripts/deploy-srv.sh ms-output-mongo latest
```
 
# Deploying WMCore services in cmsweb-testX kubernetes cluster

Note that many of these services depend on CouchDB, so you must first deploy CouchDB in your dev cluster, as explained in the section above.

Deployment of these services can be achieved with the automation provided in this wiki [k8s-automation](https://github.com/dmwm/WMCore/wiki/WMCore-central-services-deployment-k8#automation), where in short.
You need to first define a list of the services that you would like to deploy:
```
serviceList="reqmgr2 \
             reqmgr2-tasks \
             reqmgr2ms-monitor \
             reqmgr2ms-transferor \
             reqmgr2ms-rulecleaner \
             reqmgr2ms-output \
             reqmgr2ms-unmerged-t1 \
             reqmgr2ms-unmerged-t2t3us \
             reqmgr2ms-unmerged-t2t3 \
             workqueue \
             reqmon \
             reqmon-tasks \
             t0_reqmon \
             t0_reqmon-tasks"
```

Then, having a clone of the CMSKubernetes repository, you can deploy all their **secrets** with:
```
cd $HOME/CMSKubernetes/kubernetes/cmsweb/
for service in $serviceList
do
  ./scripts/deploy-secrets.sh dmwm $service $HOME/private/cmsweb-deploy/services_config
done
```

and now with all the secrets available, you can proceed with the deployment of the services:
```
for service in $serviceList
do
  ./scripts/deploy-srv.sh $service 2.1.6
done
```

**One time action**
If you have problems deploying WMCore services in the cluster, with the following error:
```
Error from server (NotFound): secrets "dmwm-keys-secrets" not found
```
you need to contact the CMSWEB/HTTP team, such that they can install this key in the cluster.

NOTE: if you ever need to re-deploy any of the secrets, e.g. you change the credentials or add/change some configuration parameters, you can use the `deploy-secrets.sh` script. Keep in mind that a manual restart of the service is required, to ensure that the new configuration/secrets is properly loaded:
```
# get list of pods
kubectl -n dmwm get pods

# restart specific POD which need to re-read your secret
kubectl -n dmwm delete pod --wait=false <name-of-your-pod>
```

## Restarting all the replicas for a given service
If you push in configuration or secrets changes to a given service, you will need to restart all the replicas/PODs such that it can be properly loaded.

If you are not sure what the service name is, you can list all of them with:
```
kubectl get deploy -n dmwm
```

Now that you know which service you want to get restarted, you can restart all the PODs with the following command (where deployment-name would be, for instance, `reqmgr2`):
```
kubectl rollout restart deploy <deployment-name> -n dmwm

## and similar for CouchDB
kubectl delete -f $HOME/private/cmsweb-deploy/CMSKubernetes/kubernetes/cmsweb/services/couchdb.yaml
```

## Cleaning up your old services
If you want to delete all the current PODs from the `dmwm` and `couchdb` namespaces, you can run the following command:
```
for service in $serviceList
do
  kubectl delete -f $HOME/private/cmsweb-deploy/CMSKubernetes/kubernetes/cmsweb/services/${service}.yaml
done
## and similar for CouchDB
kubectl delete -f $HOME/private/cmsweb-deploy/CMSKubernetes/kubernetes/cmsweb/services/couchdb.yaml
```

## Debugging PODs crashing at the startup
If the service deployment didn't go through and your POD keeps crashing and restarting, hence not allowing you to open a bash inside the pod for further debugging, you can run the following command to get the tail of the pod log:
```
kubectl logs ms-monitor-65469d7cc-qgqt5 -n dmwm
```

## WMCore Dockefiles
For CMSWEB services, which WMCore services belongs to, we keep all Dockerfiles in the following repository area: https://github.com/dmwm/CMSKubernetes/tree/master/docker Each individual directory named by service name, e.g. `reqmgr2` is for ReqMgr2 WMCore service. It contains at least Dockerfile and may contain additional auxiliary files used during docker build process. So far for WMCore services we have two distinct areas:
- docker/xxx represents package area currently used in CMSWEB images and its Dockerfiles are based on RPM based images for WMCore xxx package
- docker/pypy/xxx represents package area for Dockerfile based on pypy approach

For example:
- [docker/reqmgr2](https://github.com/dmwm/CMSKubernetes/tree/master/docker/reqmgr2) represents RPM based Dockerfile area for reqmgr2 service
- [docker/pypy/reqmgr2](https://github.com/dmwm/CMSKubernetes/tree/master/docker/pypireqmgr2) represent pypi based Dockerfile area for reqmgr2 service