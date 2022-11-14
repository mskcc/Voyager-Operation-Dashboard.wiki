## Run api

You can access runs in beagle using the endpoint:
```
http://localhost:8081/v0/run/api
```

Here is a single run using the parameter `full=true`
```json
{
  "id": "639d5289-12b7-497d-bdfe-fd1587b795bd",
  "name": "CMO-CH run 36 of 38",
  "status": "COMPLETED",
  "tags": {
    "assay": "CMO-CH",
    "labHeadName": "Robert Phillips",
    "igoRequestId": "66722_SC",
    "labHeadEmail": "monique03@gmail.com",
    "sampleNameTumor": "66722_SC_2",
    "sampleNameNormal": "66722_SC_19"
  },
  "app": "138f5351-59b8-4d54-8796-296727481e8d",
  "inputs": [...],
  "outputs": [...],
  "status_url": "http://silo:5001/v0/run/api/639d5289-12b7-497d-bdfe-fd1587b795bd",
  "created_date": "2022-11-09T14:45:43.495240-05:00",
  "started": "2022-11-05T05:49:12-04:00",
  "submitted": "2022-11-05T05:05:12-04:00",
  "job_statuses": {},
  "execution_id": "22b48d46-48af-4139-a3a2-4baed7ac7ec3",
  "output_metadata": {},
  "output_directory": "/effect/almost/dog/past.",
  "operator_run": "0f10dbb9-68a4-4c55-bf8c-8a9715a5f9f5",
  "job_group": "b0b3214c-8245-4093-9312-6cfeb765e7b7",
  "notify_for_outputs": [],
  "finished_date": "2022-11-07T14:49:12-05:00",
  "message": {}
}
```
### Key Descriptions
`ID`
: The unique id for the run object

`name`
: The name of the run

`status`
: The status of the run, possible values are: `CREATING, READY, RUNNING, FAILED, COMPLETED, ABORTED`

`tags`
: App specific metadata associated with this run. This can include information such as:
| Tag   | Description |
| ----------- | ----------- |
| sampleName.*      | Sample information       |
| igoRequestId   | Project information       |

`app`
: The pipeline used by this particular run

`inputs`
: This field can be ignored

`outputs`
: This field can be ignored

`status_url`
: This field can be ignored

`created_date`
: The date the run was created

`started`
: The date the run was started

`submitted`
: The date the run was submitted to be run. 

> **Note** Submitted date is not when the run starts but when it was queued up. If a run has a submitted date but not a started date, it means it is pending on the system.

`job_statuses`
: This field can be ignored

`execution_id`
: The external TOIL id used to find the run in the filesystem

`output_metadata`
: Some metadata associated with the sample used in this run

`output_directory`
: The directory where the output of the run will be stored

`operator_run`
: The id for the operator_run, a collection of runs associated with this particular project

`job_group`
: The id of this particular project

`notify_for_outputs`
: This field can be ignored

`finished_date`
: The date the run has finished. This could be the completed date or the failure date, depending on the status of this run

`message`
: This field can be ignored

## Querying the run api
You can query the run api through the endpoint mentioned above. Here is a description of the parameters you can use with that query.

`page`
: The page number to view on the paginated results

`page_size`
: The number of results per page on the paginated results

`status`
: Filter the results be status, accepts any valid status name

`job_group`
: Limit the search to specific projects. Accepts a list of valid job group uuids.

`apps`
: Only show results for specific pipelines. Accepts a list of valid app uuids

`ports`
: This field can be ignored

`tags`
: Filter results by tag/value. This needs to be in the `name:value` format. For example, for the run above you would use: `assay:CMO-CH`

`request_ids`
: Filter results by request id

`sample_ids`
: Filter results by sample id

`jira_ids`
: Filter results by jira id

`run_ids`
: List runs to be included in this query

`values_run`
: Get the value of keys in the run. Use underscore for child objects. For example, to get all requestIds you would use `tags__igoRequestId`

`run_distribution`
: This field can be ignored

`full`
: Show all information for a particular run. If not set to true, it will return a truncated response.

`count`
: Show the number of run objects that satisfy the query

`created_date_timedelta`
: Show only runs that were created this many hours from now

> **Note**: For time inputs use the `YYYY-MM-DDThh:mm:ssTZD` format. Such as: `2022-11-09T14:45:43.495240-05:00`

`created_date_gt`
: Show only runs created after this date.

`created_date_lt`
: Show only runs created before this date.

`modified_date_timedelta`
: Show only runs that were modified this many hours from now

`modified_date_gt`
: Show only runs modified after this date.

`modified_date_lt`
: Show only runs modified before this date.

