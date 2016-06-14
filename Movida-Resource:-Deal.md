### Introduction

A Deal provides a way to store all rights information as agreed in a licensing deal, where a set of umbrella rights will be agreed (license windows, business models, devices, platforms, etc.) and a list of features or series with equal or different availability windows will be governed by them.

There are two types of Deals based in how we describe they period Archive or Catchup Deals

This is how an Archive Deal looks through the API:

```xml
<deal>
  <id type="integer">123</id>
  <name>Marvel Deal 2013</name>
  <external-id>Marvel2013</external-id>
  <right-type>archive</right-type>
  <starts type="date">2014-10-10</starts>
  <ends type="date">2015-10-31</ends>
  <rights-updated-at type="datetime">2014-10-01T00:00:00Z</rights-updated-at>
  <minimum-exploitation type="integer">10</minimum-exploitation>
  <maximum-exploitation type="integer">30</maximum-exploitation>
  <parity>start+end</parity>
  <link href="https://movida.example.com/api/deals/123" rel="self"/>
  <link href="https://movida.example.com/api/deals/123/rights" rel="rights"/>
  <link href="https://movida.example.com/api/deals/123/metadata" rel="metadata"/>
  <link href="https://movida.example.com/api/licensors/114" rel="licensor"/>
  <link href="https://movida.example.com/deals/123/granted_requirements" rel="granted_requirements"/>
  <link href="https://movida.example.com/deals/123/specific_platforms" rel="specific_platforms"/>
</deal>
```

This is how an Catchup Deal looks through the API:

```xml
<deal>
  <id type="integer">123</id>
  <name>Marvel Deal 2013</name>
  <external-id>Marvel2013</external-id>
  <right-type>archive</right-type>
  <start-offset-value>1</start-offset-value>
  <start-offset-unit>hours</start-offset-unit>
  <start-offset-reference>after_tx_ends</start-offset-reference>
  <end-offset-value>30</start-offset-value>
  <end-offset-unit>days</start-offset-unit>
  <end-offset-reference>after_tx_ends</start-offset-reference>
  <rights-updated-at type="datetime">2014-10-01T00:00:00Z</rights-updated-at>
  <minimum-exploitation type="integer">10</minimum-exploitation>
  <maximum-exploitation type="integer">30</maximum-exploitation>
  <parity>start+end</parity>
  <link href="https://movida.example.com/api/deals/123" rel="self"/>
  <link href="https://movida.example.com/api/deals/123/rights" rel="rights"/>
  <link href="https://movida.example.com/api/deals/123/metadata" rel="metadata"/>
  <link href="https://movida.example.com/api/licensors/114" rel="licensor"/>
  <link href="https://movida.example.com/deals/123/granted_requirements" rel="granted_requirements"/>
  <link href="https://movida.example.com/deals/123/specific_platforms" rel="specific_platforms"/>
  <link href="https://movida.example.com/linear_channels/2" rel="reference_tx_channel"/>
</deal>
```

> ***NOTE:*** This resource links can be expanded using the [expand option](https://github.com/bebanjo/almodovar/wiki/Movida-API#the-expand-me-some-nodes-trick) except the rights, licensor, granted_requirements and specific_platforms links.

### GET a list of all deals in the account

Deals are linked from the root of the API, through the link identified with the `rel="deals"` attribute:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<movida>
  <!-- ... -->
  <link rel="deals" href="https://movida.example.com/api/deals">
</movida>
```

Following that link, we can fetch the list of deals in the current account.

`curl --digest -u robot_user https://movida.example.com/api/deals`

```xml
<?xml version='1.0' encoding='utf-8' ?>
<deals type='array'>
  <total-entries>2</total-entries>
  <link href="https://movida.example.com/api/deals?page=2" rel="next"/>
  <deal>
    <id type="integer">2</id>
    <name>Marvel Deal 2013</name>
    <external-id>Marvel2013</external-id>
    <right-type>archive</right-type>
    <starts type="date">2014-10-10</starts>
    <ends type="date">2015-10-31</ends>
    <rights-updated-at type='datetime'>2014-10-26T04:47:09Z</rights-updated-at>
    <minimum-exploitation nil="true"/>
    <maximum-exploitation nil="true"/>
    <parity nil="true"/>
    <link rel="self" href="https://movida.example.com/deals/2"/>
    <link rel="rights" href="https://movida.example.com/deals/2/rights"/>
    <link rel="metadata" href="https://movida.example.com/deals/2/metadata"/>
    <link rel="granted_requirements" href="https://movida.example.com/deals/2/granted_requirements"/>
    <link rel="specific_platforms" href="https://movida.example.com/deals/2/specific_platforms"/>
  </deal>
  <deal>
    <id type="integer">4</id>
    <name>Supply License #1 : A3MI </name>
    <external-id></external-id>
    <right-type>archive</right-type>
    <starts type="date">2014-06-10</starts>
    <ends type="date">2015-07-01</ends>
    <rights-updated-at type='datetime'>2014-06-01T04:47:09Z</rights-updated-at>
    <minimum-exploitation nil="true"/>
    <maximum-exploitation nil="true"/>
    <parity nil="true"/>
    <link rel="self" href="https://movida.example.com/deals/4"/>
    <link rel="rights" href="https://movida.example.com/deals/4/rights"/>
    <link rel="metadata" href="https://movida.example.com/deals/4/metadata"/>
    <link rel="granted_requirements" href="https://movida.example.com/deals/4/granted_requirements"/>
    <link rel="specific_platforms" href="https://movida.example.com/deals/4/specific_platforms"/>
  </deal>
</deals>
```

Note that this is a paginated resource. By default, only 50 Deals will be included in each page but you can override this default by using the `per_page` parameter described in the next section. The `total-entries` attribute will indicate the total number of entries and the links `rel="next"` and `rel="prev"` provide the next and the previous pages links.

#### Accepted parameters

**external_id** – You can filter the list of deals by passing in an `external_id`. This attribute can be used to store the ID of that specific deal in an external system.

```bash
$ curl --digest -u robot_user http://movida.example.com/api/deals?external_id=Marvel2013
```

```xml
<?xml version='1.0' encoding='utf-8' ?>
<deals type='array'>
  <total-entries>1</total-entries>
  <deal>
    <id type="integer">2</id>
    <name>Marvel Deal 2013</name>
    <external-id>Marvel2013</external-id>
    <right-type>archive</right-type>
    <starts type="date">2014-06-10</starts>
    <ends type="date">2015-07-01</ends>
    <rights-updated-at type='datetime'>2014-10-26T04:47:09Z</rights-updated-at>
    <minimum-exploitation nil="true"/>
    <maximum-exploitation nil="true"/>
    <parity nil="true"/>
    <link rel="self" href="https://movida.example.com/deals/2"/>
    <link rel="rights" href="https://movida.example.com/deals/2/rights"/>
    <link rel="metadata" href="https://movida.example.com/deals/2/metadata"/>
    <link rel="granted_requirements" href="https://movida.example.com/deals/2/granted_requirements"/>
    <link rel="specific_platforms" href="https://movida.example.com/deals/2/specific_platforms"/>
  </deal>
</deals>
```

**per_page** – Number of elements returned in each page. The maximum value allowed is 200 and the default is 50.

### GET a single Deal

Just do a GET to the URI of the Deal (the one in the attribute `rel="self"`):

`curl --digest -u robot_user https://movida.example.com/api/deals/2`

```xml
<?xml version='1.0' encoding='utf-8' ?>
<deal>
  <id type="integer">2</id>
  <name>Marvel Deal 2013</name>
  <external-id>Marvel2013</external-id>
  <right-type>archive</right-type>
  <starts type="date">2014-06-10</starts>
  <ends type="date">2015-07-01</ends>
  <rights-updated-at type='datetime'>2014-06-01T04:47:09Z</rights-updated-at>
  <minimum-exploitation nil="true"/>
  <maximum-exploitation nil="true"/>
  <parity nil="true"/>
  <link rel="self" href="https://movida.example.com/deals/2"/>
  <link rel="rights" href="https://movida.example.com/deals/2/rights"/>
  <link rel="metadata" href="https://movida.example.com/deals/2/metadata"/>
  <link rel="granted_requirements" href="https://movida.example.com/deals/2/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/deals/2/specific_platforms"/>
</deal>
```

### Deal attributes

* **id** (_mandatory_): Movida internal identifier of the deal.
* **name** (_mandatory_): the name of the deal.
* **external-id** (_optional_): the identifier of the deal in the external system.
* **right-type** (_mandatory_): the type of the rights the deal is composed of. Possible values are "archive" and "catchup". Its an inmutable attribute.
* **starts** (_optional_): For archive/catchup deals, the date from which, the deal applies.
* **ends** (_optional_): For archive/catchup deals, the date until which, the deal applies.
* **start-offset-value** (_optional_): For catchup deals, one of the attributes to define the start from which, the deal applies. Allowed values are positive integers. If specified you need to provide `<start-offset-unit>` and `<start-offset-reference>` to define the start completely. 
* **start-offset-unit** (_optional_): For catchup deals, one of the attributes to define the start from which, the deal applies. Allowed values are: minutes, hours, days, weeks, months, years. If specified you need to provide `<start-offset-value>` and `<start-offset-reference>` to define the start completely.
* **start-offset-reference** (_optional_): For catchup deals, one of the attributes to define the start from which, the deal applies. Allowed values are: before_tx_starts, after_tx_starts, after_tx_ends and after_date. If specified you need to provide `<start-offset-value>` and `<start-offset-reference>` to define the start completely.
* **reference-start-date** (_optional_): For catchup deals, one of the attributes to define the start from which, the deal applies. If the `<start-offset-reference>` is _after_date_ you must need to provide a value (of type date) for this attribute.
* **end-offset-value** (_optional_): For catchup deals, one of the attributes to define the end until which, the deal applies. Allowed values are positive integers. If specified you need to provide `<end-offset-unit>` and `<end-offset-reference>` to define the end completely.
* **end-offset-unit** (_optional_): For catchup deals, one of the attributes to define the end until which, the deal applies. Allowed values are: minutes, hours, days, weeks, months, years. If specified you need to provide `<end-offset-value>` and `<end-offset-reference>` to define the end completely.
* **end-offset-reference** (_optional_): For catchup deals, one of the attributes to define the end until which, the deal applies. Allowed values are: after_start, after_tx_ends and after_last_episode. If specified you need to provide `<end-offset-value>` and `<end-offset-unit>` to define the end completely.
* **reference-tx-nth** (_optional_): For catchup deals, one of the attributes to define the start from which, the deal applies. Allowed values are: 1 2 3 4 5 6 7 8 9 10 11 12 and all.
* **rights-updated-at** (_read_only_): a timestamp indicating when the rights association with the deal has been updated the last time, in ISO8601 format. Will be nil if there is no rights elements yet. This value is refreshed when:
  * Any granted requirement is added to, updated or removed from the deal
  * Any right is added to, updated or removed from the deal
* **minimum-exploitation** (_optional_): indicates the minimum duration in days on exploitation. Allowed values are: nil (if there is no such limit) and integer values greater or equal than 0. If a value maximum_explotation is provided too must be lower than that.
* **maximum-exploitation** (_optional_): indicates the maximum duration in days on exploitation. Allowed values are: nil (if there is no such limit) and integer values greater or equal than 0. If a value minimum_explotation is provided too must be higher than that.
* **parity** (_optional_): indicates if schedule entries must be specified en every platform with the same: start date, end date or same start and end dates. Allowed values are: nil (if there is no such restriction), 'start', 'end', and 'start+end'

> **minimum-exploitation**, **maximum-exploitation** and **parity** attributes are currently on development   
  
### Create a new Deal

To create a Deal, you just need to POST the proper XML representation of a Deal (similar to the ones you get when fetching) to the URL that you can find in the link `rel="deals"` of the root of the API.

For example, this POST would create a Deal: (we’ll use curl’s @ option, which reads the data that is to be posted to the URL from a file)

```bash
$ cat payload.xml
```
```xml
<?xml version='1.0' encoding='utf-8' ?>
<deal>
  <name>Marvel Deal 2013</name>
  <external-id>Marvel2013</external-id>
  <right-type>archive</right-type>
  <starts type="date">2014-06-10</starts>
  <ends type="date">2015-07-01</ends>
</deal>
```

```bash
$ curl --digest -u robot_user:password -H "Content-Type: application/xml" -X POST -d @payload.xml "https://movida.example.com/api/deals"
```
Movida will return the full XML of the Deal just created:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<deal>
  <id type="integer">2</id>
  <name>Marvel Deal 2013</name>
  <external-id>Marvel2013</external-id>
  <right-type>archive</right-type>
  <starts type="date">2014-06-10</starts>
  <ends type="date">2015-07-01</ends>
  <rights-updated-at type='datetime'>2014-06-01T04:47:09Z</rights-updated-at>
  <minimum-exploitation nil="true"/>
  <maximum-exploitation nil="true"/>
  <parity nil="true"/>
  <link rel="self" href="https://movida.example.com/deals/2"/>
  <link rel="rights" href="https://movida.example.com/deals/2/rights"/>
  <link rel="metadata" href="https://movida.example.com/deals/2/metadata"/>
  <link rel="granted_requirements" href="https://movida.example.com/deals/2/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/deals/2/specific_platforms"/>
</deal>
```

In the case you want to create a catchup deal where each license window can be put up starting _0 days_ _after the start of each transmission_ in _any channel_. And each episode must be put down _30 days_ after _its transmission date_ you need to provide the following payload
 
```bash
$ cat payload.xml
```
```xml
<?xml version='1.0' encoding='utf-8' ?>
<deal>
  <name>Marvel Deal 2016</name>
  <external-id>Marvel2016</external-id>
  <right-type>catchup</right-type>
  <start-offset-value type="integer">0</start-offset-value>
  <start-offset-unit>days</start-offset-unit>
  <start-offset-reference>after_tx_starts</start-offset-reference>
  <end-offset-value type="integer">30</end-offset-value>
  <end-offset-unit>days</end-offset-unit>
  <end-offset-reference>after_tx_ends</end-offset-reference>
  <reference-tx-nth>all</reference-tx-nth>
</deal>
``` 

```bash
$ curl --digest -u robot_user:password -H "Content-Type: application/xml" -X POST -d @payload.xml "https://movida.example.com/api/deals"
```
Movida will return the full XML of the Deal just created:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<deal>
  <id type="integer">2</id>
  <name>Marvel Deal 2016</name>
  <external-id>Marvel2016</external-id>
  <right-type>catchup</right-type>
  <start-offset-value type="integer">0</start-offset-value>
  <start-offset-unit>days</start-offset-unit>
  <start-offset-reference>after_tx_starts</start-offset-reference>
  <end-offset-value type="integer">30</end-offset-value>
  <end-offset-unit>days</end-offset-unit>
  <end-offset-reference>after_tx_ends</end-offset-reference>
  <reference-tx-nth>all</reference-tx-nth>
  <rights-updated-at type='datetime'>2014-06-01T04:47:09Z</rights-updated-at>
  <minimum-exploitation nil="true"/>
  <maximum-exploitation nil="true"/>
  <parity nil="true"/>
  <link rel="self" href="https://movida.example.com/deals/2"/>
  <link rel="rights" href="https://movida.example.com/deals/2/rights"/>
  <link rel="metadata" href="https://movida.example.com/deals/2/metadata"/>
  <link rel="granted_requirements" href="https://movida.example.com/deals/2/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/deals/2/specific_platforms"/>
</deal>
```

### Updating a Deal

You can update an existing Deal sending a PUT request to the URL of the Deal (that you can get from its link `rel="self"`). You only need to include those attributes of the Deal that you wish to update:

```bash
$ cat payload.xml
```
```xml
<?xml version='1.0' encoding='utf-8' ?>
<deal>
  <name>Marvel Deal 2014</name>
</deal>
```

```bash
$ curl --digest -u robot_user:password -H "Content-Type: application/xml" -X PUT -d @payload.xml "https://movida.example.com/api/deals/2"
```
Movida will return the full XML of the Deal just updated:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<deal>
  <id type="integer">2</id>
  <name>Marvel Deal 2014</name>
  <external-id>Marvel2013</external-id>
  <right-type>archive</right-type>
  <starts type="date">2014-06-10</starts>
  <ends type="date">2015-07-01</ends>
  <rights-updated-at type='datetime'>2014-06-01T04:47:09Z</rights-updated-at>
  <minimum-exploitation nil="true"/>
  <maximum-exploitation nil="true"/>
  <parity nil="true"/>
  <link rel="self" href="https://movida.example.com/deals/2"/>
  <link rel="rights" href="https://movida.example.com/deals/2/rights"/>
  <link rel="metadata" href="https://movida.example.com/deals/2/metadata"/>
  <link rel="granted_requirements" href="https://movida.example.com/deals/2/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/deals/2/specific_platforms"/>
</deal>
```

When updating a Deal is not possible to change its **right-type**

### Deleting a Deal

You can also delete a Deal using a DELETE request to the Deal URL:

```bash
$ curl --digest -u robot_user:password -X DELETE "https://movida.example.com/api/deals/2"
```

Note that deleting a Deal won't delete its series in cascade. Those series will keep existing but they won't belong to any Deal.
