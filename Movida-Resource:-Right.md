> ***IMPORTANT:*** This resource is not yet available in the API and what's described in this document is tentative and subject to change.

### Introduction

Movida Rights represent the time window in which a content can be displayed. They are part of a Deal and apply on a feature or a series.

### Get a list of rights from a Deal

Given an existing Deal, for example:

```xml
<deal>
  <id type="integer">123</id>
  <name>Marvel Deal 2013</name>
  <external-id>Marvel2013</external-id>
  <right-type>archive</right-type>
  <link rel="self" href="https://movida.example.com/deals/123"/>
  <link rel="rights" href="https://movida.example.com/deals/123/rights"/>
</deal>
```

All the rights of that deal can be obtained by following the link `rel="rights"`:

`curl --digest -u robot_user https://movida.example.com/api/deals/123/rights`

```xml
<rights type="array">
  <right>
    <id type="integer">4</id>
    <external-id>RR12-4</external-id>
    <right-type>archive</right-type>
    <starts type="datetime">2010-10-10T10:30</starts>
    <ends type="datetime">2011-10-10T12:30</ends>
    <episode-selection-type>all</episode-selection-type>
    <episode-selection></episode-selection>
    <link rel="self" href="https://movida.example.com/rights/4"/>
    <link rel="licensable" href="http://movida.example.com/title_groups/1"/>
    <link rel="deal" href="http://movida.example.com/deals/2"/>
  </right>
  <right>
    <id type="integer">5</id>
    <external-id>RR12-5</external-id>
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
    <external-id></external-id>
    <right-type>archive</right-type>
    <starts type="datetime">2013-01-10T10:30</starts>
    <ends type="datetime">2015-01-00T00:00</ends>
    <episode-selection-type>except</episode-selection-type>
    <episode-selection>1,2-7,8,10</episode-selection>
    <link rel="self" href="https://movida.example.com/rights/6"/>
    <link rel="licensable" href="http://movida.example.com/titles/3"/>
    <link rel="deal" href="http://movida.example.com/deals/2"/>
  </right>
</rights>
```