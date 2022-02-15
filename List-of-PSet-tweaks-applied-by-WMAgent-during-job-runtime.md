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

More detailed information on the Scram environment and the environment used while running the CMSSW executable:

https://github.com/dmwm/WMCore/wiki/Notes-about-environment-variables-passed-to-the-Scram-environment-or-modified-when-running-the-CMSSW-executable

## SetupCMSSWPset prescript

- Each CMSSW step (cmsRun1, cmsRun2, etc) will call [SetupCMSSWPset once](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py)
The command looks like this (note SetupCMSSWPset is called via ScriptInvoke)

```
2020-07-15 00:03:37,065:INFO:Scram:    Invoking command: /cvmfs/cms.cern.ch/slc6_amd64_gcc491/cms/cmssw/CMSSW_7_4_0/external/slc6_amd64_gcc491/bin/python2.7 -m WMCore.WMRuntime.ScriptInvoke WMTaskSpace.cmsRun1 SetupCMSSWPset

```
   - Note the command above calls SetupCMSSWPset via ScriptInvoke, which will [load the job step object](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/ScriptInvoke.py#L49-L71). This what we would need to change in WMCore


The WMTweak.applyTweak needs the following input parameters:
* Self.process, which is the stepSection  object
* A PSetTweak object
* A fixupDict dictionary, to make sure Psets and configuration values exist.

Where the pset tweaks are defined at 4 different stages:

1. [Task](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L775-L776) pset tweaks
Input: StepSection of FwjReport object
   - [Parameters modified](https://github.com/dmwm/WMCore/blob/master/src/python/PSetTweaks/WMTweak.py#L385-L393):
      ```
      - process.GlobalTag.globaltag
      - process.GlobalTag.DBParameters.transactionId
      ```
2. [Job](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L785-L786) Pset tweaks
   - Input: WMBS Job object
   - [Parameters modified:](https://github.com/dmwm/WMCore/blob/master/src/python/PSetTweaks/WMTweak.py#L398-L501)
      ```
      process.source.firstLuminosityBlock
      process.source.fileNames
      process.source.secondaryFileNames
      process.source.firstEvent
      process.maxEvents.input
      process.source.skipEvents
      process.source.lumisToProcess
      ```

3. [Output module](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L797-L798) Pset tweaks
   - Input parameters: 
      - Module output, gotten from here
      - WMBS Job object
   - Parameters modified:
   ```
   process.<outMod>.fileName
   process.<outMod>.logicalFileName
   ```
      - Where outMod is the output module, e.g.:
         `.input.outputModule = 'AODSIMoutput'`

4. Random generator tweak
   - Input parameters: None (but uses getBaggage() method from WMBS job object)
   - Parameters modified:
   ```
   process.RandomNumberGeneratorService.<randService>.initialSeed
   ```
      - Where randService comes from: `RandomNumberGeneratorService.x_internal_name`

## Generation of Pset tweaks

Refer to the following presentation for details about the generation of these tweaks and how they are fetched in WMConfigCache:

https://indico.cern.ch/event/946436/contributions/3977022/attachments/2087948/3507926/Upload%20to%20ReqMgr2%202020%2008%2014.pdf

## PSet tweak examples and job environment to reproduce the whole pset tweak stages procedure 

The following repository:

https://gitlab.cern.ch/khurtado/psettweakmigration/

provides the following:

1. A set of PSet tweaks and input files (inside the `test` directory) for the following stages:

- Task level, Job level, Output module level

It also provides the output files as gotten by the current Pset tweaks methods. They can be used with a standalone script replacement, as long as python includes the CMSSW release modules (details in the README file in the repository)

2. A job sandbox environment

This allows the user to run a production job, generate and apply the Pset tweaks interactively. It can be used to modify [SetupCMSSWPset](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py) with a different [applyTweak](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L291) method, for example.

Note files will be generated for cmsRun1 to cmsRun6, but jobTweaks will only be applied to cmsRun1, as the subsequent ones are treated via [chain Processing](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L781-L786) instead.

Please, read the [README file](https://gitlab.cern.ch/khurtado/psettweakmigration/-/blob/master/README.md) for more details on how to use these files.

## Parameters modified outside PSet tweaks

- [Add `CondorStatusService` section](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L639)
- [Number of cores and event streams](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L750-L768)
- [Handle Repack, Merge/alcaharvesting and CERN special settings](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L722-L729)

When `chainedProcessing` is enabled, [a chain processing modification](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L781-L782) is performed rather than the job level tweaking. 

- [Chained processes input/output mapping](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L342-L374), only if `chainedProcessing` is enabled

After that, pileup is checked:

- [PileUp](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L376-L407)

The following parameters are also modified directly in the Step object (`self.process`) without creating/applying a PSet Tweak object and are applied [after the Output module and Random seeding stages](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L804-L820)

- [Performance settings](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L324-L340)
- [Event numbers in the producers](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L517-L530)
- [fixup the dqmFileSaver](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L532-L562)
- [tweak for jobs reading LHE articles from CERN](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L564-L576)
- tweak jobs for [enforceGUIDInFileName](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L644-L684)

Finally, there is some [logic](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L822-L841) that modifes some other parameters in the configuration (skipBadFiles, eventsPerLumi, maxSecondsUntilRampdown, overrideCatalog).

## Notes on the code
It seems [psetTweak](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMSpec/Steps/Fetchers/CMSSWFetcher.py#L52) is always `None` in the configuration. It's never set. However, with the way [CMSSWFetcher](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMSpec/Steps/Fetchers/CMSSWFetcher.py#L52-L60) writes the configuration into the sandbox, a "None" filename is used to write the configuration. E.g.:

https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMSpec/Steps/Fetchers/CMSSWFetcher.py#L60
`./WMSandbox/TOP-RunIISummer19UL16wmLHEGEN-00075_0/cmsRun1/None`

Nonetheless, the following code in [SetupCMSSWStep](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L770-L772):

evaluates PsetTweak to `None` properly, so the method `applyPSetTweak` is never applied. With that said, if PSetTweak was not `None`, we don't have the `applyPSetTweak` method defined anywehere, so this would fail. 

In summary, I'm not sure what this lines of code are for:

https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L770-L772

but it's probably legacy and can be taken out. The tweaks seem to be created not from the config gotten from `CacheConfig` directly, but rather from the WMWorkload  WMBS Job objects. To investigate further.

Issue: https://github.com/dmwm/WMCore/issues/9878

## Methods in SetupCMSSW that require SCRAM

- [createProcess](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L192-L237)
For certain [scenarios](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L708-L720), e.g.: repack, merge steps; we need to create the PSet itself, using `Configuration.DataProcessing` in FWCore.  

- [handleSeeding](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L302-L322)
Requires `IOMC.RandomEngine.RandomServiceHelper`
- [handleEnforceGUIDInFileName](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L644-L684)
This feature depends on the CMSSW release to use, which makes more sense to handle in the CMSSW script itself.

-  [handlePileup](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L376-L493)
This pileup settings. It uses private methods that depend on using the keys and values of the [PSet.producers and PSet.filters](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L486-L488). The values depend on `cms.EDProducer`.

Optional?
The following methods don't really need to be moved out of the WMCore SetupCMSSWPset script, but doing so would allow to avoid keeping track of specific CMSSW version releases for support of X or Y functionality. We would need to implement a way to pass some parameters from e.g.: the jobBag object though.

- [handleDQMFileSaver ](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L532-L562)
We would need to send in some information from the jobBag object somehow though, e.g.: runlimits, multirun, etc (so it's probably easier to keep it in WMCore and just put this in the tweak).
- [handleSpecialCERNMergeSettings](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L613-L629)
- [handleCondorStatusService ](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L631-L642)
- [handleEnforceGUIDInFileName](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L644-L684)
This one would also need [this logic](https://github.com/dmwm/WMCore/blob/2b83d1262ae2f447486f97f0f6b6e2afd02677a1/src/python/WMCore/WMRuntime/Tools/Scram.py#L106-L141) to determine if `EnforceGUIDInFileName` is supported.


## Methods in SetupCMSSW that require reading from the Pset (besides the one above)


- [handleProducersNumberOfEvents](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L517-L530)
Requires reading the key names from process.producers
- [fixUpProcess](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L259-L289)
Reads keys from process.outputModules

Initialize some fields with default values. Reads Pset to see if fields exist and add values to subfields.

- [fixupGlobalTag]
(https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L27-L39)
- [fixupFirstRun](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L59-L68)
- [fixupGlobalTagTransaction](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L42-L56)
- [fixupLastRun](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L71-L80)
- [fixupLumisToProcess](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L83-L92)
- [fixupSkipEvents](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L95-L104)
- [fixupFirstEvent](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L107-L116)
- [fixupMaxEvents](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L119-L130)
- [moreFixupNames](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L133-L165)

Although, maybe we could make the dictionary anyway, and have some option that if the field/subfield exists with some value, then do not touch.

All the optionals from above too:

- [handleDQMFileSaver ](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L532-L562)
We would need to send in some information from the jobBag object somehow though, e.g.: runlimits, multirun, etc (so it's probably easier to keep it in WMCore and just put this in the tweak).
- [handleSpecialCERNMergeSettings](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L613-L629)
- [handleCondorStatusService ](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L631-L642)
- [handleEnforceGUIDInFileName](https://github.com/dmwm/WMCore/blob/master/src/python/WMCore/WMRuntime/Scripts/SetupCMSSWPset.py#L644-L684)
This one would also need [this logic](https://github.com/dmwm/WMCore/blob/2b83d1262ae2f447486f97f0f6b6e2afd02677a1/src/python/WMCore/WMRuntime/Tools/Scram.py#L106-L141) to determine if `EnforceGUIDInFileName` is supported.

# Update (11-13-20)
- Need to test createProcess, handleCERNMergeSettings
- Will update interactive suite with more example use-cases (e.g.: chainSteps)
- TODO: Replace TweakMaker with tweak_maker_lite and make sure they pass through the WM testbed properly.
- TODO: After changes are committed, test python 3