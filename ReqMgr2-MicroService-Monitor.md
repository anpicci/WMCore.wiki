This MicroService is supposed to monitor the input data placement made by the Transferor MicroService, and depending on the transfer status and its completion, it has to make a request status transition (to `staged`), which would then allow Global WorkQueue to fetch those requests and proceed with the chunk of work and workqueue elements creation.

This module is - at the moment - set as a thread of the Unified/Transferor MicroService. In the future we could allocate it to its own process and increase the overall performance of the service.

Now talking about tasks and steps that this Monitor MS has to take, we can order them as (still not a very exhaustive and detailed description!!!):
1. fetch all the workflows in the `staging` status in ReqMgr2
2. provided those requests, fetch all the workflow transfer documents from ReqMgr AuxDB
 * filter those transfer documents according to the last time they were looked at (so looking at the `timestamp`/`lastupdate` value). If the lastupdate was shorter than X hours (let's call it 4h for now), then we skip it this cycle. Otherwise, proceed with this request.
3. find out the campaign names within a request and fetch its configuration from ReqMgr AuxDB
4. using the transfer ids available in the transfer document, make calls to PhEDEx/Rucio in order to get the status of those transfers; then calculate the transfer status completion. There are a possible cases here:
 * if ALL transfers type (primary, secondary, etc) are above the minimum completion thresholds -as defined in the campaign - then a) update the transfer doc and b) update the request status to `staged`
 * if NOT ALL transfers are above the minimum completion thresholds, then update the transfer doc with the new completion value and proceed to the next workflow
 * IF there are no transfers under the workflow transfer doc - thus no input data at all - then move the workflow to `staged`

This algorithm is supposed to run every 15min or so. We might also want to limit the amount of workflows considered in every cycle.

**Open questions**

Do we want to monitor the subscriptions and act upon issues and/or stuck transfers? Or we just assume transfers will eventually succeed? Alerts have to be created for bad input placement (bad transfers) as well.