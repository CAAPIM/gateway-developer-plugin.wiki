This is a file containing the scheduled tasks that are available in the gateway.
The scheduled tasks configuration file is expected to be in the `config` directory. It should be either `scheduled-tasks.yml` or `scheduled-tasks.json`.

An example `scheduled-tasks.yml` file would look like:
```yaml
  recurring-scheduled-task:
    policy: "example-folder/a-policy-backed-service.xml"
    isOneNode: false
    jobType: "Recurring"
    jobStatus: "Scheduled"
    cronExpression: "0 0 */1 * * ?"
    shouldExecuteOnCreate: false
    properties:
      someKey: "someValue"
  one-time-scheduled-task:
    policy: "example-folder/a-policy-backed-service.xml"
    isOneNode: false
    jobType: "One time"
    jobStatus: "Scheduled"
    executionDate: "2018-11-14T17:51:33.836Z"
    shouldExecuteOnCreate: false
    properties:
      someKey: "someValue"

```
The above example will create two scheduled tasks:
* A scheduled tasks called `recurring-scheduled-task` with a policy backed service from the policy file located at: `example-folder/a-policy-backed-service.xml`
  * isOneNode: whether or not this task is for all nodes in a cluster or for this particular node
  * jobType: if set to `Recurring`, the `cronExpression` field must be filled out.
  * jobStatus: `Scheduled` or `Disabled`. `Disabled` mode will create the scheduled task entity and prevent the task from running.
  * shouldExecuteOnCreate: if true, this task will run immediately after container starts, and then follow the cronExpression for the recurring schedule. If false, this task will only follow the cronExpression for the recurring schedule.
* A scheduled tasks called `one-time-scheduled-task` with a policy backed service from the policy file located at: `example-folder/a-policy-backed-service.xml`
  * jobType: if set to `One time`, the `executionDate` field must be filled out.
  * shouldExecuteOnCreate: if true, this task will run immediately after container starts, and then again on the executionDate. If false, this task will only run on the executionDate.


The same JSON representation would look like:
```json
{
  "recurring-scheduled-task": {
    "policy": "example-folder/a-policy-backed-service.xml",
    "isOneNode": false,
    "jobType": "Recurring",
    "jobStatus": "Scheduled",
    "cronExpression": "0 0 */1 * * ?",
    "shouldExecuteOnCreate": false,
    "properties": {
      "someKey": "someValue"
    }
  },
  "one-time-scheduled-task": {
    "policy": "example-folder/a-policy-backed-service.xml",
    "isOneNode": false,
    "jobType": "One time",
    "jobStatus": "Scheduled",
    "executionDate": "2018-11-14T17:51:33.836Z",
    "shouldExecuteOnCreate": false,
    "properties": {
      "someKey": "someValue"
    }
  }
}
```

# Environment
Scheduled tasks cannot be created using environment properties.