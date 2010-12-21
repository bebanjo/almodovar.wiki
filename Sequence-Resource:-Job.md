h1. Introduction

A *Job* represents a work order in the system, and it is essentially a set of tasks that need to be accomplished before a specific due date. This is how it looks like:

bc. <?xml version='1.0' encoding='utf-8' ?>
<job>
  <name>Ironman 2</name>
  <due-date type='date'>2010-05-05T00:00:00+02:00</due-date>
  <licensor-name>Warner</licensor-name>
  <status>pending</status>
  <tasks-status>pending</tasks-status>
  <assets-status>not_received</assets-status>
  <link href="http://sequence.local/api/work_areas/52/jobs/12875" rel="self"></link>
  <link href="http://sequence.local/api/work_areas/52" rel="work_area"></link>
  <link href="http://sequence.local/api/work_areas/52/jobs/12875/assets" rel="assets"></link>
  <link href="http://sequence.local/api/work_areas/52/jobs/12875/tasks" rel="tasks"></link>
  <link href="http://sequence.local/api/work_areas/52/jobs/12875/notes" rel="notes"></link>
  <link href="http://sequence.local/api/work_areas/52/jobs/12875/problems" rel="problems"></link>
</job>

h3. Available attributes:

h4. Name (name) 

_Read/Write String_

The Job Name. Normally a Movie or an episode

h4. Due Date (due_date) 

_Read/Write "ISO-8601":http://www.w3.org/TR/NOTE-datetime Date)_

This is the date by which the Job should be completed. 

h4. Ends At (ends-at)

-String: Optional for Job Creation_

This is the end date for a given Job. Normally corresponds with the end date of a Video On Demand availability/license window.

h4. Template (template)

-String: Required for Job Creation_

This identifies the name of the workflow template that needs to be used when creating the job. The tasks and assets defined on that template would be the ones that would get associated to the new Job. A template with that name must exist in the account of the Job creation will fail

h4. Licensor Name (licensor-name)

_Read/Write String_

This is the name of the Licensor or Production Company associated to this Job. It is used to request Materials and for filtering purposes.

h4. Tags List (tag_list)

_Optional for Job Creation_

This is a comma separated list of tags that can be used to describe the job. They can be then used in Sequence for filtering.

h4. Status (status) 

_Read Only String_ 

This is a summary of the possible statuses of a Job, which is derived from the statuses of its tasks and assets. The status cannot be changed directly in the Job, it will change according to the status of its tasks and assets. The possible values are the following:

late: A Job will be "late" if at least one asset or task is pending and the *Due Date* is in the past
pending: A Job will be "pending" if at least one asset or task is pending and the *Due Date* is in the future
done: A Job will be "done" when all tasks and assets have been completed.

h4. Assets Status (assets-status)

_Read Only String_ 

This is a summary of the statuses of the Assets of a given Job. As it is derived from the status of its Assets, it cannot be updated directly. The possible values are the following:

not_received: When none of the Assets of the Job have been completed.
partly_received: When at least one Asset has been marked as received and there is at least one asset still to be received for that given Job.
received: When all Assets of the Job have been marked as received.

h4. Tasks Status (tasks-status)

_Read Only String_ 

This is a summary of the statuses of the Tasks of a given Job, and it is derived from the status of its tasks. It will only change as the status of its tasks change, so it cannot be changed directly. The possible values are the following:

pending: When none of the tasks of the Job have been completed.
in_progress: When at least one task has been completed and there is at least one task still pending for that given Job.
completed: When all tasks of the Job have been completed.

h3. Resources of a Job

A Job can expect many Assets. More at [[Sequence Resource: Asset]]
A Job can have many Tasks. More at [[Sequence Resource: Task]]
A Job can have many Problems. More at [[Sequence Resource: Problem]]
A Job can have many Notes. More at [[Sequence Resource: Note]]

h4. Creating a Job

In order to create a Job, it is necessary to POST a Job XML to the Jobs URL of a given "Work Area". Let's say we want to create a JOB in a Work Area with id 10, we would post to a URL like the following:

bc. https://sequence.example.com/api/work_areas/10/jobs

The required attributes to create a Job are the following (see above for descriptions):

* name
* due-date
* licensor-name
* template

The optional attributes are:

* ends_at  (If not specified, the job will by default have and end date of 2 months after its due date)
* tag_list

This is what the body of an example POST request should look like:

bc. <job>
  <name>Mulholland Drive</name>
  <due-date>2010-12-31</due-date>
  <ends-at>2011-01-31</ends_at>
  <template>Ingest</template>
  <licensor-name>Miramax</licensor-name>
  <tag_list>Drama, Surreal</tag_list>
</job>


