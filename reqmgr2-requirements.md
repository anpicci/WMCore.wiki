- ProcessingString by default should be what is already defined in the request
- AcquisitionEra by default should be set to the campaign name (although there is at least one exception to this rule because the campaign begins with a number)
- ProcessingVersion by default should be 1, but if any of the output datasets of the workflow would conflict with any existing datasets in DBS and/or PhEDEx, this number should be incremented as necessary
- the LFNbase should be set appropriately, e.g. /store/data, /store/mc, /store/himc, ...
- for run-dependent MC ReDigi, the splitting should be changed automatically to event splitting and set such that at least 500 (PU_RD1) or 2000 (PU_RD2) jobs will be created
- even if there was just a simple default site as well (e.g. Tier-1 with input dataset 100% on disk), then this would be very useful

Other comments
- for redigi workflows, there should be a check that the pileup dataset is on disk at the site you want to assign the workflow to
- if the input dataset for a ReReco or ReDigi workflow is not PRODUCTION or VALID, then assignment should fail

This covers most of what we have in the assignment script (there are some other things like changing timeouts, max merge events and/or memory limits based on the campaign but these are less important).