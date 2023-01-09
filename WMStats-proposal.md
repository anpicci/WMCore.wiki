This wiki collects set of actions and thoughts about WMStats re-design proposal.

The WMStats will consist of two independent services:
- WMStats cache server which will communicate with CouchDB (primary source of information)
  - it is responsible for serving data from CouchDB to other clients
- WMStats UI server to represent WMStats data to end-users

- server data from cache not from couch
- re-evaluate data that might not be needed
- schema
- benchmark between different data representation (dynamic vs static keys, find
  CPU, RAM and how to scale)
- write proposal for summer student
  - we need APIs
  - we need mock data
  - we need UI to adapt new schema
  - we need to decide on technology, language, etc.
  - we need to find producer/consumers of this data
  - flexible filters (dynamically generated at run-time or static pre-process)

```
[
   {"workflow": "bla-bla'.
   "nevents:},
]
```