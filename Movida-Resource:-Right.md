> **Note:** We have new docs! Please make your changes there [bebanjo/docs](https://github.com/bebanjo/docs)

### Introduction

Movida Rights represent the time window in which a content can be displayed. They apply on a feature or a series and they might be part of a Deal or not.

This is how an Archive Right looks like:

```xml
<right>
  <id type="integer">4</id>
  <external-id>RR12-4</external-id>
  <right-type>archive</right-type>
  <starts type="date">2010-10-10</starts>
  <ends type="date">2011-10-10</ends>
  <episode-selection-type>except</episode-selection-type>
  <episode-selection>1,7-9</episode-selection>
  <clearances-included type="boolean">true</clearances-included>
  <utility-limit type="integer">3</utility-limit>
  <repeats type="boolean">false</repeats>
  <minimum-exploitation type="integer">10</minimum-exploitation>
  <maximum-exploitation type="integer">30</maximum-exploitation>
  <parity>start+end</parity>
  <link rel="self" href="https://movida.example.com/rights/4"/>
  <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
  <link rel="deal" href="http://movida.example.com/deals/2"/>
  <link rel="granted_requirements" href="https://movida.example.com/rights/4/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/rights/4/specific_platforms"/>
</right>
```

This is how an Catchup Right looks through the API:

```xml
<right>
  <id type="integer">5</id>
  <external-id>RR12-5</external-id>
  <right-type>catchup</right-type>
  <start-offset-value>1</start-offset-value>
  <start-offset-unit>hours</start-offset-unit>
  <start-offset-reference>after_tx_ends</start-offset-reference>
  <end-offset-value>30</start-offset-value>
  <end-offset-unit>days</start-offset-unit>
  <end-offset-reference>after_tx_ends</start-offset-reference>
  <episode-selection-type>except</episode-selection-type>
  <episode-selection>1,7-9</episode-selection>
  <clearances-included type="boolean">true</clearances-included>
  <utility-limit type="integer">3</utility-limit>
  <repeats type="boolean">false</repeats>
  <minimum-exploitation type="integer">10</minimum-exploitation>
  <maximum-exploitation type="integer">30</maximum-exploitation>
  <parity>start+end</parity>
  <link rel="self" href="https://movida.example.com/rights/4"/>
  <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
  <link rel="deal" href="http://movida.example.com/deals/2"/>
  <link rel="granted_requirements" href="https://movida.example.com/rights/4/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/rights/4/specific_platforms"/>
  <link href="https://movida.example.com/linear_channels/2" rel="reference_tx_channel"/>
</right>
```

### Right attributes

* **id** (_mandatory_): Movida internal identifier of the right.
* **external-id** (_optional_): the identifier of the right in the external system.
* **right-type** (_mandatory_): the type of the right. Possible values are "archive" and "catchup". Its an inmutable attribute.
* **starts** (_optional_): For archive/catchup right, the date/timestamp representing when the right starts.
* **ends** (_optional_): For archive/catchup right, the date/timestamp representing when the right ends.
* **start-offset-value** (_optional_): For catchup rights, one of the attributes to define when the right starts. Allowed values are positive integers. If specified you need to provide `<start-offset-unit>` and `<start-offset-reference>` to define the start completely.
* **start-offset-unit** (_optional_): For catchup rights, one of the attributes to define when the right starts. Allowed values are: minutes, hours, days, weeks, months, years. If specified you need to provide `<start-offset-value>` and `<start-offset-reference>` to define the start completely.
* **start-offset-reference** (_optional_): For catchup rights, one of the attributes to define when the right starts. Allowed values are: before_tx_starts, after_tx_starts, after_tx_ends and after_date. If specified you need to provide `<start-offset-value>` and `<start-offset-reference>` to define the start completely.
* **reference-start-date** (_optional_): For catchup rights, one of the attributes to define when the right starts. If the `<start-offset-reference>` is _after_date_ you must need to provide a value (of type date) for this attribute.
* **end-offset-value** (_optional_): For catchup rights, one of the attributes to define when the right ends. Allowed values are positive integers. If specified you need to provide `<end-offset-unit>` and `<end-offset-reference>` to define the end completely.
* **end-offset-unit** (_optional_): For catchup rights, one of the attributes to define when the right ends. Allowed values are: minutes, hours, days, weeks, months, years. If specified you need to provide `<end-offset-value>` and `<end-offset-reference>` to define the end completely.
* **end-offset-reference** (_optional_): For catchup rights, one of the attributes to define when the right ends. Allowed values are: after_start, after_tx_ends and after_last_episode. If specified you need to provide `<end-offset-value>` and `<end-offset-unit>` to define the end completely.
* **reference-tx-nth** (_optional_): For catchup rights, one of the attributes to define when the right ends. Allowed values are: 1 2 3 4 5 6 7 8 9 10 11 12 and all.
* **episode-selection-type** (_optional_): this attribute only makes sense for rights defined on series. Can take three different values:
  * `all`: the right applies to all episodes in the series.
  * `only`: the right applies to the episode specified in the attribute `<episode-selection>`.
  * `except`: the right applies to all episodes except those specified in the attribute `<episode-selection>`.
* **episode-selection** (_optional_): this attribute only makes sense when `<episode-selection-type>` has the values `only` or `except`. Its purpose is to specify a range of episodes, separating the episode numbers by commas or by a dash. A dash range means that all the episodes in that range are included. For example:
  * `1,3-5,7,9` range includes the episodes 1, 3, 4, 5, 7 and 9
  * `1-3,9,11-13` range includes the episodes 1, 2, 3, 9, 11, 12 and 13
* **clearances-included** (_optional_): if not specified at creation it will default to true.
* **utility-limit** (_optional_): indicates the maximum number of episodes on a series that can be available to any one time. So this attribute can only be set on rights applied to series. Allowed values are: nil (if theres is no such restriction) and positive integers greater than 0.
* **repeats** (_optional_): if not specified at creation it will defaut to false. Indicates if an episode cannot be repeated until all episodes in the series have been scheduled. So this attribute can only be set on rights applied to series. Allowed values are: true or false
* **minimum-exploitation** (_optional_): indicates the minimum duration in days on exploitation. Allowed values are: nil (if there is no such limit) and integer values greater or equal than 0. If a value maximum_explotation is provided too must be lower than that.
* **maximum-exploitation** (_optional_): indicates the maximum duration in days on exploitation. Allowed values are: nil (if there is no such limit) and integer values greater or equal than 0. If a value minimum_explotation is provided too must be higher than that.
* **parity** (_optional_): indicates if schedule entries must be specified en every platform with the same: start date, end date or same start and end dates. Allowed values are: nil (if there is no such restriction), 'start', 'end', and 'start+end'

### Get a list of all rights in the current account

Rights are linked from the root of the API, through the link identified with the `rel="rights"` attribute:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<movida>
  <!-- ... -->
  <link rel="rights" href="https://movida.example.com/api/rights">
</movida>
```

Following that link, we can fetch the list of rights in the current account.

```bash
$ curl --digest -u robot_user:password https://movida.example.com/api/rights
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rights>
  <total-entries>113</total-entries>
  <link rel="next" href="https://movida.bebanjo.net/api/rights?page=1"/>
  <link rel="prev" href="https://movida.bebanjo.net/api/rights?page=3"/>
  <right>
    <id type="integer">5</id>
    <external-id>RR12-5</external-id>
    <right-type>catchup</right-type>
    <!-- ... -->
  </right>
  <right>
    <id type="integer">6</id>
    <external-id>RR11-5</external-id>
    <right-type>archive</right-type>
    <!-- ... -->
  </right>
  <!-- ... -->
<rights>
```

Note that this is a paginated resource. By default, only 50 Rights will be included in each page but you can override this default by using the `per_page` parameter described in the next section. The `total-entries` attribute will indicate the total number of entries and the links `rel="next"` and `rel="prev"` should be used to get the next and the previous pages.

#### Accepted Parameters

You can filter the list of Rights returned using the following parameters:

**external_id** – It will return only the Right with the exact given external_id (if any).

**per_page** – Number of elements returned in each page. The maximum value allowed is 200 and the default is 50.

**page** – Number of the page you want to be returner. 

### Get a list of rights from a Deal

Given an existing Deal, for example:

```xml
<deal>
  <id type="integer">2</id>
  <name>Marvel Deal 2013</name>
  <external-id>Marvel2013</external-id>
  <right-type>archive</right-type>
  <minimum-exploitation nil="true"/>
  <maximum-exploitation nil="true"/>
  <parity nil="true"/>
  <link rel="self" href="https://movida.example.com/deals/2"/>
  <link rel="rights" href="https://movida.example.com/deals/2/rights"/>
</deal>
```

All the rights of that deal can be obtained by following the link `rel="rights"`:

```bash
curl --digest -u robot_user https://movida.example.com/api/deals/2/rights
```

```xml
<rights type="array">
  <right>
    <id type="integer">4</id>
    <external-id>RR12-4</external-id>
    <right-type>archive</right-type>
    <starts type="date">2010-10-10</starts>
    <ends type="date">2011-10-10</ends>
    <episode-selection-type>all</episode-selection-type>
    <clearances-included type="boolean">true</clearances-included>
    <utility-limit nil="true"/>
    <repeats type="boolean">false</repeats>
    <minimum-exploitation nil="true"/>
    <maximum-exploitation nil="true"/>
    <parity nil="true"/>
    <link rel="self" href="https://movida.example.com/rights/4"/>
    <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
    <link rel="deal" href="http://movida.example.com/deals/2"/>
    <link rel="granted_requirements" href="https://movida.example.com/rights/4/granted_requirements"/>
    <link rel="specific_platforms" href="https://movida.example.com/rights/4/specific_platforms"/>
  </right>
  <right>
    <id type="integer">5</id>
    <right-type>archive</right-type>
    <starts type="date">2011-11-10</starts>
    <ends type="date">2012-10-10</ends>
    <episode-selection-type>only</episode-selection-type>
    <episode-selection>1-5,7,9</episode-selection>
    <clearances-included type="boolean">true</clearances-included>
    <utility-limit nil="true"/>
    <repeats type="boolean">false</repeats>
    <minimum-exploitation nil="true"/>
    <maximum-exploitation nil="true"/>
    <parity nil="true"/>
    <link rel="self" href="https://movida.example.com/rights/5"/>
    <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
    <link rel="deal" href="http://movida.example.com/deals/2"/>
    <link rel="granted_requirements" href="https://movida.example.com/rights/5/granted_requirements"/>
    <link rel="specific_platforms" href="https://movida.example.com/rights/5/specific_platforms"/>
  </right>
  <right>
    <id type="integer">6</id>
    <external-id>RR12-5</external-id>
    <right-type>archive</right-type>
    <starts type="date">2013-01-10</starts>
    <ends type="date">2015-01-00T00:00</ends>
    <clearances-included type="boolean">true</clearances-included>
    <minimum-exploitation nil="true"/>
    <maximum-exploitation nil="true"/>
    <parity nil="true"/>
    <link rel="self" href="https://movida.example.com/rights/6"/>
    <link rel="licensable" href="http://movida.example.com/titles/3"/>
    <link rel="deal" href="http://movida.example.com/deals/2"/>
    <link rel="granted_requirements" href="https://movida.example.com/rights/6/granted_requirements"/>
    <link rel="specific_platforms" href="https://movida.example.com/rights/6/specific_platforms"/>
  </right>
</rights>
```

### Get a list of rights from a feature or series

Given an existing feature, for example:

```xml
  <title>
    <id type="integer">12</id>
    <name>Silicon Computers</name>
    <title>Silicon Computers</title>
    <external-id nil="true"/>
    <title-type>feature</title-type>
    <tags></tags>
    <link href="https://staging-movida.bebanjo.net/api/titles/12" rel="self"/>
    <link href="https://staging-movida.bebanjo.net/api/titles/12/schedule" rel="schedule"/>
    <link href="https://staging-movida.bebanjo.net/api/titles/12/availability_windows" rel="availability_windows"/>
    <link href="https://staging-movida.bebanjo.net/api/titles/12/title_groups" rel="title_groups"/>
    <link href="https://staging-movida.bebanjo.net/api/licensors/114" rel="licensor"/>
    <link href="https://staging-movida.bebanjo.net/api/titles/12/images" rel="images"/>
    <link href="https://staging-movida.bebanjo.net/api/titles/12/assets" rel="assets"/>
    <link href="https://staging-movida.bebanjo.net/api/titles/12/metadata" rel="metadata"/>
    <link href="https://staging-movida.bebanjo.net/api/titles/12/blackouts" rel="blackouts"/>
    <link href="https://staging-movida.bebanjo.net/api/titles/12/rights" rel="rights"/>
    <link href="https://staging-movida.bebanjo.net/api/titles/12/trailers" rel="trailers"/>
  </title>
```

All the rights of that deal can be obtained by following the link `rel="rights"`:

```bash
curl --digest -u robot_user https://movida.example.com/api/titles/12/rights
```

```xml
<rights type="array">
  <right>
    <id type="integer">7</id>
    <external-id>FR2</external-id>
    <right-type>archive</right-type>
    <starts type="date">2013-10-10</starts>
    <ends type="date">2014-10-10</ends>
    <clearances-included type="boolean">true</clearances-included>
    <minimum-exploitation nil="true"/>
    <maximum-exploitation nil="true"/>
    <parity nil="true"/>
    <link rel="self" href="https://movida.example.com/api/rights/7"/>
    <link rel="licensable" href="http://movida.example.com/api/titles/12"/>
    <link rel="granted_requirements" href="https://movida.example.com/rights/7/granted_requirements"/>
    <link rel="specific_platforms" href="https://movida.example.com/rights/7/specific_platforms"/>
  </right>
  <right>
    <id type="integer">8</id>
    <right-type>archive</right-type>
    <starts type="date">2011-11-10</starts>
    <ends type="date">2012-10-10</ends>
    <clearances-included type="boolean">true</clearances-included>
    <minimum-exploitation nil="true"/>
    <maximum-exploitation nil="true"/>
    <parity nil="true"/>
    <link rel="self" href="https://movida.example.com/rights/8"/>
    <link rel="licensable" href="http://movida.example.com/api/titles/12"/>
    <link rel="granted_requirements" href="https://movida.example.com/rights/8/granted_requirements"/>
    <link rel="specific_platforms" href="https://movida.example.com/rights/8/specific_platforms"/>
  </right>
</rights>
```

### Get a single right

Just do a GET to the URI of the Right (the one in the attribute `rel="self"`):

```bash
curl --digest -u robot_user https://movida.example.com/rights/6
```

```xml
<right>
  <id type="integer">6</id>
  <external-id>RR12-5</external-id>
  <right-type>archive</right-type>
  <starts type="date">2013-01-10</starts>
  <ends type="date">2015-01-00T00:00</ends>
  <clearances-included type="boolean">true</clearances-included>
  <minimum-exploitation nil="true"/>
  <maximum-exploitation nil="true"/>
  <parity nil="true"/>
  <link rel="self" href="https://movida.example.com/rights/6"/>
  <link rel="licensable" href="http://movida.example.com/titles/3"/>
  <link rel="deal" href="http://movida.example.com/deals/2"/>
  <link rel="granted_requirements" href="https://movida.example.com/rights/6/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/rights/6/specific_platforms"/>
</right>
```

### Creating rights for a deal

To create a right, you just need to POST a proper XML Right representation (similar to the ones you get when fetching a deal or a licensable) to the rights URL of a given deal or licensable. As explained above, that URL is in the link node whose 'rel' attribute equals 'rights'.

For example, the following XML issued as a POST to the rights URL of a deal would create a right (we’ll use curl’s @ option, which reads data to be posted from a file):

```bash
cat right.xml
```
```xml
<right>
  <external-id>RR12-4</external-id>
  <right-type>archive</right-type>
  <starts type="date">2010-10-10</starts>
  <ends type="date">2011-10-10</ends>
  <episode-selection-type>except</episode-selection-type>
  <episode-selection>1,3</episode-selection>
  <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
</right>
```

```bash
curl --digest -u robot_user:password -H "Content-Type: application/xml" -X POST -d @right.xml "https://movida.example.com/api/deals/9/rights"
```

Movida will return the full XML of the right just created:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<right>
  <id type="integer">13</id>
  <external-id>RR12-4</external-id>
  <right-type>archive</right-type>
  <starts type="date">2010-10-10</starts>
  <ends type="date">2011-10-10</ends>
  <episode-selection-type>except</episode-selection-type>
  <episode-selection>1,3</episode-selection>
  <clearances-included type="boolean">true</clearances-included>
  <utility-limit nil="true"/>
  <repeats type="boolean">false</repeats>
  <minimum-exploitation nil="true"/>
  <maximum-exploitation nil="true"/>
  <parity nil="true"/>
  <link rel="self" href="http://movida.example.com/api/rights/13"/>
  <link rel="deal" href="http://movida.example.com/deals/9"/>
  <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
  <link rel="granted_requirements" href="https://movida.example.com/rights/13/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/rights/13/specific_platforms"/>
</right>
```

When creating a right for a deal the `right-type` must be equal to the deal's `right-type`

A right for a feature or a series can be created the same way, issuing a POST request to that feature or series rights url.

In the case you want to create a catchup right for a series where each episode can be put up starting _0 days_ _after the start of each transmission_ in _any channel_. And each episode must be put down _30 days_ after _its transmission date_ you need to provide the following payload

```bash
$ cat payload.xml
```
```xml
<?xml version='1.0' encoding='utf-8' ?>
<right>
  <external-id>Marvel2016</external-id>
  <right-type>catchup</right-type>
  <start-offset-value type="integer">0</start-offset-value>
  <start-offset-unit>days</start-offset-unit>
  <start-offset-reference>after_tx_starts</start-offset-reference>
  <end-offset-value type="integer">30</end-offset-value>
  <end-offset-unit>days</end-offset-unit>
  <end-offset-reference>after_tx_ends</end-offset-reference>
  <reference-tx-nth>all</reference-tx-nth>
  <episode-selection-type>all</episode-selection-type>
</right>
```

```bash
$ curl --digest -u robot_user:password -H "Content-Type: application/xml" -X POST -d @payload.xml "https://movida.example.com/api/title_groups/1/rights"
```
Movida will return the full XML of the Right just created:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<right>
  <id type="integer">2</id>
  <external-id>Marvel2016</external-id>
  <right-type>catchup</right-type>
  <start-offset-value type="integer">0</start-offset-value>
  <start-offset-unit>days</start-offset-unit>
  <start-offset-reference>after_tx_starts</start-offset-reference>
  <end-offset-value type="integer">30</end-offset-value>
  <end-offset-unit>days</end-offset-unit>
  <end-offset-reference>after_tx_ends</end-offset-reference>
  <reference-tx-nth>all</reference-tx-nth>
  <episode-selection-type>all</episode-selection-type>
  <utility-limit nil="true"/>
  <repeats type="boolean">false</repeats>
  <minimum-exploitation nil="true"/>
  <maximum-exploitation nil="true"/>
  <parity nil="true"/>
  <link rel="self" href="https://movida.example.com/rights/2"/>
  <link rel="licensable" href="https://staging-movida.bebanjo.net/api/title_groups/1"/>
  <link rel="granted_requirements" href="https://movida.example.com/rights/2/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/rights/2/specific_platforms"/>
</right>
```

To create granted_requirements for a right refer to the [Movida Resource: Granted Requirement page](https://github.com/bebanjo/almodovar/wiki/Movida-Resource:-Granted-Requirement)

#### Inheriting attributes from the Deal

> This is still on development

When you create a Right from a Deal you can omit some attributes because those attributes will be inherited from the Deal itself.

In the case of Deal of Archive type you can omit `right-type`, `starts` and `ends` when creating a Right. So those attributes will be populate with the values on the Deal.

If you have the following Deal:

```xml
<deal>
  <id type="integer">123</id>
  <name>Marvel Deal 2013</name>
  <external-id>Marvel2013</external-id>
  <right-type>archive</right-type>
  <starts type="date">2014-10-10</starts>
  <ends type="date">2015-10-31</ends>
  <rights-updated-at type="datetime">2014-10-01T00:00:00Z</rights-updated-at>
  <minimum-exploitation>1</minimum-exploitation>
  <maximum-exploitation>10</maximum-exploitation>
  <parity>start+end</parity>
  <link href="https://staging-movida.bebanjo.net/api/deals/123" rel="self"/>
  <link href="https://staging-movida.bebanjo.net/api/deals/123/rights" rel="rights"/>
  <link href="https://staging-movida.bebanjo.net/api/deals/123/metadata" rel="metadata"/>
  <link href="https://staging-movida.bebanjo.net/api/licensors/114" rel="licensor"/>
  <link href="https://movida.example.com/deals/2/granted_requirements" rel="granted_requirements"/>
</deal>
```

And you create the following Right

```bash
cat right.xml
```
```xml
<right>
  <external-id>RR12-5</external-id>
  <episode-selection-type>except</episode-selection-type>
  <episode-selection>1,3</episode-selection>
  <link rel="licensable" href="http://movida.example.com/title_groups/2"/>
</right>
```

```bash
curl --digest -u robot_user:password -H "Content-Type: application/xml" -X POST -d @right.xml "https://movida.example.com/api/deals/123/rights"
```

You'll get the following Right

```xml
<?xml version="1.0" encoding="UTF-8"?>
<right>
  <id type="integer">15</id>
  <external-id>RR12-5</external-id>
  <right-type>archive</right-type>
  <starts type="date">2014-10-10</starts>
  <ends type="date">2015-10-31</ends>
  <episode-selection-type>except</episode-selection-type>
  <episode-selection>1,3</episode-selection>
  <clearances-included type="boolean">true</clearances-included>
  <utility-limit nil="true"/>
  <repeats type="boolean">false</repeats>
  <minimum-exploitation>1</minimum-exploitation>
  <maximum-exploitation>10</maximum-exploitation>
  <parity>start+end</parity>
  <link rel="self" href="http://movida.example.com/api/rights/15"/>
  <link rel="deal" href="http://movida.example.com/deals/123"/>
  <link rel="licensable" href="http://movida.example.com/title_groups/2"/>
  <link rel="granted_requirements" href="https://movida.example.com/rights/15/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/rights/15/specific_platforms"/>
</right>
```

As you see `starts`, `ends` and `right-type` are inherited from the Deal. Besides the Right is created with the same `granted_requirements` and `specific_platforms` than the Deal. These resources __cannot be modified__ when the Right is linked to a Deal.

### Updating a right

As our [[Introduction and Conventions]] page suggests, you can update a right issuing a PUT request to each right URI:

```bash
cat right_update.xml
```

```xml
<right>
  <episode-selection-type>only</episode-selection-type>
  <episode-selection>1,2</episode-selection>
</right>
```

```bash
curl --digest -u robot_user:password -H "Content-Type: application/xml" -X PUT -d @right_update.xml "https://movida.example.com/api/rights/13"
```
As always Movida will return the full XML of the right just updated:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<right>
  <id type="integer">13</id>
  <external-id>RR12-4</external-id>
  <right-type>archive</right-type>
  <starts type="date">2010-10-10</starts>
  <ends type="date">2011-10-10</ends>
  <episode-selection-type>only</episode-selection-type>
  <episode-selection>1,2</episode-selection>
  <clearances-included type="boolean">true</clearances-included>
  <utility-limit nil="true"/>
  <repeats type="boolean">false</repeats>
  <minimum-exploitation>1</minimum-exploitation>
  <maximum-exploitation>10</maximum-exploitation>
  <parity>start+end</parity>
  <link rel="self" href="http://movida.example.com/api/rights/13"/>
  <link rel="deal" href="http://movida.example.com/deals/9"/>
  <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
  <link rel="granted_requirements" href="https://movida.example.com/rights/13/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/rights/13/specific_platforms"/>
</right>
```

### Deleting a right

Also you can delete a right using DELETE request to each right URI:

```bash
curl --digest -u robot_user:password -X DELETE "https://movida.example.com/api/rights/13"
```

The DELETE request doesn’t return anything, as that right is now gone.
