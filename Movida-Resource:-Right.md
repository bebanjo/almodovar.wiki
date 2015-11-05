### Introduction

Movida Rights represent the time window in which a content can be displayed. They apply on a feature or a series and they might be part of a Deal or not.

This is how a Movida Right looks like:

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
  <link rel="self" href="https://movida.example.com/rights/4"/>
  <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
  <link rel="deal" href="http://movida.example.com/deals/2"/>
  <link rel="granted_requirements" href="https://movida.example.com/rights/4/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/rights/4/specific_platforms"/>
</right>
```

### Right attributes

* **id** (_mandatory_): Movida internal identifier of the right.
* **external-id** (_optional_): the identifier of the right in the external system.
* **right-type** (_mandatory_): the type of the right. Possible values are "archive" and "catchup".
* **starts** (_mandatory_): a timestamp representing when the right starts.
* **ends** (_mandatory_): a timestamp representing when the right ends.
* **episode-selection-type** (_optional_): this attribute only makes sense for rights defined on series. Can take three different values:
  * `all`: the right applies to all episodes in the series.
  * `only`: the right applies to the episode specified in the attribute `<episode-selection>`.
  * `except`: the right applies to all episodes except those specified in the attribute `<episode-selection>`.
* **episode-selection** (_optional_): this attribute only makes sense when `<episode-selection-type>` has the values `only` or `except`. Its purpose is to specify a range of episodes, separating the episode numbers by commas or by a dash. A dash range means that all the episodes in that range are included. For example:
  * `1,3-5,7,9` range includes the episodes 1, 3, 4, 5, 7 and 9
  * `1-3,9,11-13` range includes the episodes 1, 2, 3, 9, 11, 12 and 13
* **clearances-included** (_optional_): if not specified at creation it will default to true.

### Get a list of rights from a Deal

Given an existing Deal, for example:

```xml
<deal>
  <id type="integer">2</id>
  <name>Marvel Deal 2013</name>
  <external-id>Marvel2013</external-id>
  <right-type>archive</right-type>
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
  <link rel="self" href="http://movida.example.com/api/rights/13"/>
  <link rel="deal" href="http://movida.example.com/deals/9"/>
  <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
  <link rel="granted_requirements" href="https://movida.example.com/rights/13/granted_requirements"/>
  <link rel="specific_platforms" href="https://movida.example.com/rights/13/specific_platforms"/>
</right>
```

A right for a feature or a series can be created the same way, issuing a POST request to that feature or series rights url. 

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
