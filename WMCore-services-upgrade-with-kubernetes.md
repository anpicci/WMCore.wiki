This wiki is meant to provide you with:
1) a checklist for upgrading WMCore services in CMSWEB testbed and/or production;
2) a simple step-by-step procedure.

For further material, please visit the other WMCore wiki pages:
* [WMCore-central-services-deployment-k8](https://github.com/dmwm/WMCore/wiki/WMCore-central-services-deployment-k8);
* [Managing-WMCore-services-in-CMSWEB-kubernetes](https://github.com/dmwm/WMCore/wiki/Managing-WMCore-services-in-CMSWEB-kubernetes)

or the detailed instructions provided by the CMSWEB team:
* [quickstart](https://cms-http-group.docs.cern.ch/k8s_cluster/quickstart/)

# Checklist

When deploying WMCore services in the CMSWEB pre-production and/or production clusters, please make sure the following steps are performed:
1. Ensure that all the relevant docker images have been successfully created and uploaded to the [CERN registry](https://registry.cern.ch/harbor/projects). Also make sure the required docker tag is available.
2. Check whether all the relevant services configuration have been merged in the [services_config](https://gitlab.cern.ch/cmsweb-k8s/services_config) repository, under the correct branch.
3. Log in to lxplus8, set the kubernetes token and load the required kubernetes environment (prod, preprod, testX).
4. Check whether you are pointing to the correct cluster environment with `kubectl config get-clusters | grep -v NAME`
5. Clone the [services_config](https://gitlab.cern.ch/cmsweb-k8s/services_config) repository and checkout the required branch (prod, preprod, test).
6. Clone the [CMSKubernetes](https://github.com/dmwm/CMSKubernetes) repository.
7. Define the list of services to be upgraded. This deployment uses the variable named `serviceList` for that.
8. IF required, update the services secrets with the script `./scripts/deploy-secrets.sh`.
9. Finally, update the WMCore services - under the `dmwm` namespace` - with the script `./scripts/deploy-srv.sh`.
10. IF couchapp changes are required, you need to log in to each CouchDB VM and run the command below (update the WMCore tag name):
```
sudo -H -u _couchdb bashs -l -c '/data/srv/current/config/couchdb/manage updatecouchapps 2.1.4.pre6 "I did read documentation"'
```
