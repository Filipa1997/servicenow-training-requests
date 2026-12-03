# Training Requests | ServiceNow

I built this application in my ServiceNow Personal Developer Instance to practise
designing, testing and troubleshooting flows in Workflow Studio.

An employee requests a training course. Courses costing up to €200 go directly
to enrolment. Above €200, the flow asks the employee’s manager for approval
and waits for a decision.

## How it works

The `Process training request` flow starts when a Training Request is created.
It reads the course cost and, when approval is required, looks up the manager
through the `Requested for` field.

Both the direct and approved paths call the same subflow,
`Enrol learner in training`. It creates an enrolment task and links it to
the original request through the `Parent` field. When the task is marked
`Closed Complete`, the subflow closes the request and adds a work note.

If the manager rejects the request, the flow closes it as `Closed Incomplete`
and records the decision in the activity history.

<img width="1738" height="900" alt="Captura de ecrã 2026-12-02 111944" src="https://github.com/user-attachments/assets/dd7b660b-8792-449a-b719-c7ef5b5bb10f" />

Courses costing €200 or less go directly to enrolment. Above €200, the manager’s approval is required. Both paths use the same enrolment subflow.


## Scenarios tested

| Course cost | Manager decision | Result |
|---|---|---|
| €200 | Approval not required | One enrolment task was created. Closing it completed the request. |
| €201 | Approved | The flow waited for approval, then created one enrolment task. |
| €201 | Rejected | The request closed as incomplete. No enrolment task was created. |

I tested all three paths by submitting new requests through the form.
Testing €200 and €201 helped me verify the exact approval threshold.
Filtering tasks by `Parent` let me check how many tasks each request created.

The [update sets](./update-sets1/) folder contains the project configuration.
Apply the update sets in this order:

1. **Foundation and approval** — creates the Training Request table, fields, access controls and initial approval flow.
2. **Enrolment and fulfilment** — adds the enrolment subflow and updates the main flow to handle approved and rejected requests.
3. **Analytics dashboard** — adds a dashboard that counts active training requests, groups all requests by approval status, and lists the active requests with their course costs and approval details.

The workflow was tested in the development instance. Installation in a separate instance has not yet been tested.
