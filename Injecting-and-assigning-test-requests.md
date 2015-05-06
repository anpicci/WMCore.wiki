This is a quick tutorial aimed for creation and assignment of tests requests into cmsweb(-testbed) or your own private machine. In order to create these requests, you need to:

1. have a valid proxy in your environment (X509_USER_PROXY)
2. download this script: https://github.com/dmwm/WMCore/blob/master/bin/inject-test-wfs.py

Here is the quick inject one workflow example
```
If you use key and cert. (need to set the correct location not exact copy of following

> export X509_USER_CERT=/data/srv/current/auth/reqmgr/dmwm-service-cert.pem
> export X509_USER_KEY=/data/srv/current/auth/reqmgr/dmwm-service-key.pem

If you use proxy

> export X509_USER_PROXY=/data/cert/myproxy.pem

in the test directory you want to install test code
> mkdir test_injection
> cd test_injection
> curl https://raw.githubusercontent.com/dmwm/WMCore/master/bin/inject-test-wfs.py > inject-test-wfs.py
> python inject-test-wfs.py -u "https://reqmgr2-dev.cern.ch" -m Integration -f TaskChainPyquenZeemumuJets_PU.json -c Agent105_Validation -r Agent105_CDB16_forceComplete -t testbed-dev -a Integ_Test -p forceComplete_Alan_TEST_v13

```
-----

In summary, here is what this script can do for you:
* it will clone WMCore repository (or it can use a local WMCore copy)
* it will use json templates available under "WMCore/test/data/ReqMgr/requests/", either from DMWM or Integration directories.
 * in general, DMWM templates should create less and smaller jobs, so you get faster results
 * the Integration templates are meant for full WMAgent or CMSWEB validations, usually longer jobs.
* it will create AND assign requests for you, according to the parameters given in the command line
* you can also only inject workflows, skipping the assignment part.  

-----

Some useful examples (**don't forget** to adapt parameters according to your needs):

**1. Injecting and assigning ALL templates under DMWM directory, against cmsweb-testbed**

`python inject-test-wfs.py -m DMWM -c DMWM_Test -r Test_bugFix_4scriptInject -t testbed-cmssrv95 -a DMWM_Test -p bugFix_TEST_injectScript_v4`

where:
* **-m**: mode, either DMWM or Integration directories
* **-c**: campaign name (so you can look for this campaign in WMStats)
* **-r**: request string (how your workflow will be named, excluding the usual username and timestamp)
* **-t**: team name (the agent you want to assign this workflow)
* **-a**: acquisition era (for TaskChain workflows, it will use the CMSSWVersion from the template - due to DQM harvesting rules...)
* **-p**: processing string (for TaskChain workflows, it will append your string provided to the TaskName)

**1. Injecting and assigning a specific template against my private services:**

`python inject-test-wfs.py -u "https://alan-cloud1.cern.ch" -m Integration -f TaskChainPyquenZeemumuJets_PU.json -c Agent105_Validation -r Agent105_CDB16_forceComplete -t alan-devvm -a Integ_Test -p forceComplete_Alan_TEST_v13`

**1. Only injecting a specific workflow but do not assigning it:**

`python inject-test-wfs.py -m DMWM -f MonteCarlo_eff.json -c Agent105_Validation -r Agent105_CDB16_forceComplete --injectOnly`
