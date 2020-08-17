# Overview

Pset tweaking is tightly coupled in WMCore, WMControl and CMSSW, and it brings complications that affect the support of multiple python versions (in CMSSW and WMCore) and job configuration (Pset) tweaks applied during runtime.


This topic is meant to be an investigation of what exactly is tweaked by WMAgent - during the job runtime; what the source of the information is (things from the workflow description? things from the WMAgent job description? things based on the site and/or storage? things related to the data to be accessed? etc)


## PSet tweaking:
The following scripts are the main ones used in the PSet tweaking:

https://github.com/dmwm/WMCore/blob/master/src/python/PSetTweaks/PSetTweak.py
https://github.com/dmwm/WMCore/blob/master/src/python/PSetTweaks/WMTweak.py

The standalone script in development to replace the tweaking part can be seen below:
https://gist.github.com/davidlange6/3b0cb365aac669a714d9f288b0bf420d

## Job runtime details

1. WMAgent executes the following script per job: 
https://github.com/dmwm/WMCore/blob/master/etc/submit.sh

2. There, Job object is [unpacked](https://github.com/dmwm/WMCore/blob/master/etc/submit.sh#L156) via [Unpacker.py](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Unpacker.py) runtime script
  - This creates job directory, unpacks the sandbox and setups environment so job can be [called](https://github.com/dmwm/WMCore/blob/master/etc/submit.sh#L170) using the [Startup](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Startup.py) runtime script
  - Sandboxes are [built](https://github.com/dmwm/WMCore/blob/0615bd977edd4ad103db7ea24f461aa794c9a104/etc/injectMonteCarloWorkflow.py#L51-L54) via [Taskmaker](https://github.com/dmwm/WMCore/blob/0615bd977edd4ad103db7ea24f461aa794c9a104/src/python/WMCore/WMSpec/Makers/TaskMaker.py#L125-L126), which calls SandBoxCreator
3. SandBoxCreator [invokes](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/SandboxCreator.py#L92) the CMSSWFetcher plugin, which will fetch the config files and Pset tweaks for the step.
  - PSetTweaks are gotten from configCache as a [JSON](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMSpec/Steps/Fetchers/CMSSWFetcher.py#L54)
  - [This line](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMSpec/Steps/Fetchers/CMSSWFetcher.py#L54) reads a json dictionary file and creates a PSetTweak object, which is saved as another JSON file.
4. Startup.py bootstraps the job and [executes](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Startup.py#L41) it 
  - The [execution method](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMSpec/WMTask.py#L364-L365) will look and use the proper executor to run [here](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMSpec/Steps/ExecuteMaster.py#L72) (e.g.: the [CMSSW executor](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMSpec/Steps/Executors/CMSSW.py))
5. For a CMSSW executor, prescripts are added [here](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMSpec/Steps/Executors/CMSSW.py#L86) and looked [here](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMSpec/Steps/ExecuteMaster.py#L128), being [SetupCMSSWPset](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py) the only one added by this method.
This is where the Pset tweaking is called.

