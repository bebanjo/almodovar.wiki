> ***IMPORTANT:*** This resource is not yet available in the API and what's described in this document is tentative and subject to change.

### Introduction

Movida Rights represent the time window in which a content can be displayed. They are part of a Deal and apply on a feature or a series.

This is how a Movida Right looks like:

```xml
<right>
  <id type="integer">4</id>
  <external-id>RR12-4</external-id>
  <right-type>archive</right-type>
  <starts type="datetime">2010-10-10T10:30</starts>
  <ends type="datetime">2011-10-10T12:30</ends>
  <episode-selection-type>except</episode-selection-type>
  <episode-selection>1,7-9</episode-selection>
  <link rel="self" href="https://movida.example.com/rights/4"/>
  <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
  <link rel="deal" href="http://movida.example.com/deals/2"/>
</right>
```

### Right attributes

* **id** (_mandatory_): Movida internal identifier of the right.
* **external-id** (_optional_): the identifier of the right in the external system.
* **right-type** (_mandatory_): the type of the right. There are two valid types: `archive` and `catchup`.
* **starts** (_mandatory_): a timestamp representing when the right starts.
* **ends** (_mandatory_): a timestamp representing when the right ends.
* **episode-selection-type** (_optional_): this attribute only makes sense for rights defined on series. Can take three different values:
  * `all`: the right applies to all episodes in the series.
  * `only`: the right applies to the episode specified in the attribute `<episode-selection>`.
  * `except`: the right applies to all episodes except those specified in the attribute `<episode-selection>`.
* **episode-selection** (_optional_): this attribute only makes sense when `<episode-selection-type>` has the values `only` or `except`. Its purpose is to specify a range of episodes, separating the episode numbers by commas or by a dash. A dash range means that all the episodes in that range are included. For example:
  * `1,3-5,7,9` range includes the episodes 1, 3, 4, 5, 7 and 9
  * `1-3,9,11-13` range includes the episodes 1, 2, 3, 9, 11, 12 and 13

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
    <starts type="datetime">2010-10-10T10:30</starts>
    <ends type="datetime">2011-10-10T12:30</ends>
    <episode-selection-type>all</episode-selection-type>
    <link rel="self" href="https://movida.example.com/rights/4"/>
    <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
    <link rel="deal" href="http://movida.example.com/deals/2"/>
  </right>
  <right>
    <id type="integer">5</id>
    <right-type>archive</right-type>
    <starts type="datetime">2011-11-10T10:30</starts>
    <ends type="datetime">2012-10-10T12:30</ends>
    <episode-selection-type>only</episode-selection-type>
    <episode-selection>1-5,7,9</episode-selection>
    <link rel="self" href="https://movida.example.com/rights/5"/>
    <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
    <link rel="deal" href="http://movida.example.com/deals/2"/>
  </right>
  <right>
    <id type="integer">6</id>
    <external-id>RR12-5</external-id>
    <right-type>archive</right-type>
    <starts type="datetime">2013-01-10T10:30</starts>
    <ends type="datetime">2015-01-00T00:00</ends>
    <link rel="self" href="https://movida.example.com/rights/6"/>
    <link rel="licensable" href="http://movida.example.com/titles/3"/>
    <link rel="deal" href="http://movida.example.com/deals/2"/>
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
  <starts type="datetime">2013-01-10T10:30</starts>
  <ends type="datetime">2015-01-00T00:00</ends>
  <link rel="self" href="https://movida.example.com/rights/6"/>
  <link rel="licensable" href="http://movida.example.com/titles/3"/>
  <link rel="deal" href="http://movida.example.com/deals/2"/>
</right>
```

### Creating rights for a deal

To create a right, you just need to POST a proper XML Right representation (similar to the ones you get when fetching a deal) to the rights URL of a given deal. As explained above, that URL is in the link node whose 'rel' attribute equals 'rights'.

For example, the following XML issued as a POST to the rights URL of a deal would create a right (we’ll use curl’s @ option, which reads data to be posted from a file):

```bash
cat right.xml
```
```xml
<right>
  <external-id>RR12-4</external-id>
  <right-type>archive</right-type>
  <starts type="datetime">2010-10-10T10:30</starts>
  <ends type="datetime">2011-10-10T12:30</ends>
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
  <starts type="datetime">2010-10-10T10:30</starts>
  <ends type="datetime">2011-10-10T12:30</ends>
  <episode-selection-type>except</episode-selection-type>
  <episode-selection>1,3</episode-selection>
  <link rel="self" href="http://movida.example.com/api/rights/13"/>
  <link rel="deal" href="http://movida.example.com/deals/9"/>
  <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
</right>
```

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
  <starts type="datetime">2010-10-10T10:30</starts>
  <ends type="datetime">2011-10-10T12:30</ends>
  <episode-selection-type>only</episode-selection-type>
  <episode-selection>1,2</episode-selection>
  <link rel="self" href="http://movida.example.com/api/rights/13"/>
  <link rel="deal" href="http://movida.example.com/deals/9"/>
  <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
</right>
```

### Deleting a right

Also you can delete a right using DELETE request to each right URI:

```bash
curl --digest -u robot_user:password -X DELETE "https://movida.example.com/api/rights/13"
```

The DELETE request doesn’t return anything, as that right is now gone.