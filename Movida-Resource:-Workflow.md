> **Note:** We have new docs! Please make your changes there [bebanjo/docs](https://github.com/bebanjo/docs)

### Introduction

If your company is using BeBanjo's Sequence product you can benefit from workflows. A Workflow is part of a Scheduling, and links a [Job resource](/bebanjo/almodovar/wiki/Sequence-Resource:-Job) from Sequence, with a Scheduling in Movida.

In Movida land, a Workflow looks like this:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<workflow>
  <status>completed</status>
  <link href="https://sequence.example.com/api/work_areas/37/jobs/48394" rel="job" />
</workflow>
```

Workflows have a `status` attribute that represents the progress. Possible values are:

- `completed`: all the tasks have been completed and all the materials have been received

- `pending`: at least there's a pending task and the materials haven't been received

- `in_progress`: no materials have been associated to the workflow yet

### Creating a new Workflow

To create a new Workflow for a Scheduling you just need to POST an empty XML Workflow representation to the proper URL. As explained above, that URL is in the link node whose 'rel' attribute equals 'workflow' in the scheduling. 

For example, this POST would create a workflow (we’ll use curl’s @ option, which reads the data that is to be posted to the URL from a file):

```bash
$ cat workflow.xml
<workflow></workflow>
```

```bash
$ curl --digest -u robot_user:password -H "Content-Type: application/xml" -X POST -d @workflow.xml "http://movida.example.com/api/schedulings/46/workflow"
```

If everything runs fine, you will get a representation of the Workflow with the status attribute which value is "sent", which means that the Scheduling has been sent to Sequence:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<workflow>
  <status>sent</status>
</workflow>
```

After a few seconds you can check for the workflow in the same URL:

```bash
$ curl --digest -u robot_user:password -H "Content-Type: application/xml" "http://movida.example.com/api/schedulings/46/workflow"
```

```xml
<?xml version='1.0' encoding='utf-8' ?>
<workflow>
  <status>pending</status>
  <link href="https://sequence.example.com/api/work_areas/37/jobs/48394" rel="job" />
</workflow>
```

Please, refer to [[Sequence-Resource:-Job]] page to get more information about Jobs.
