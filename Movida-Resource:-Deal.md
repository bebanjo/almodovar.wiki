**Disclaimer: deals `rights-updated-at` attributes (see below) are in progress and not publicly released yet**

### Introduction

A Deal provides a way to store all rights information as agreed in a licensing deal, where a set of umbrella rights will be agreed (license windows, business models, devices, platforms, etc.) and a list of features or series with equal or different availability windows will be governed by them.

This is how a Deal looks through the API:

```xml
<deal>
  <id type="integer">123</id>
  <name>Marvel Deal 2013</name>
  <external-id>Marvel2013</external-id>
  <right-type>archive</right-type>
  <starts type="date">2014-10-10</starts>
  <ends type="date">2015-10-31</ends>
  <rights-updated-at type="datetime">2014-10-01T00:00:00Z</rights-updated-at>
  <link href="https://staging-movida.bebanjo.net/api/deals/615" rel="self"/>
  <link href="https://staging-movida.bebanjo.net/api/deals/615/rights" rel="rights"/>
  <link href="https://staging-movida.bebanjo.net/api/deals/615/metadata" rel="metadata"/>
  <link href="https://staging-movida.bebanjo.net/api/licensors/114" rel="licensor"/>
  <link href="https://movida.example.com/deals/2/granted_requirements" rel="granted_requirements"/>
</deal>
```

> ***NOTE:*** This resource links can be expanded using the [expand option](https://github.com/bebanjo/almodovar/wiki/Movida-API#the-expand-me-some-nodes-trick) except the rights, licensor and granted_requirements links.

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
    <link rel="self" href="https://movida.example.com/deals/2"/>
    <link rel="rights" href="https://movida.example.com/deals/2/rights"/>
    <link rel="metadata" href="https://movida.example.com/deals/2/metadata"/>
    <link rel="granted_requirements" href="https://movida.example.com/deals/2/granted_requirements"/>
  </deal>
  <deal>
    <id type="integer">4</id>
    <name>Supply License #1 : A3MI </name>
    <external-id></external-id>
    <right-type>archive</right-type>
    <starts type="date">2014-06-10</starts>
    <ends type="date">2015-07-01</ends>
    <rights-updated-at type='datetime'>2014-06-01T04:47:09Z</rights-updated-at>
    <link rel="self" href="https://movida.example.com/deals/4"/>
    <link rel="rights" href="https://movida.example.com/deals/4/rights"/>
    <link rel="metadata" href="https://movida.example.com/deals/4/metadata"/>
    <link href="https://movida.example.com/deals/47/granted_requirements" rel="granted_requirements"/>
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
    <link rel="self" href="https://movida.example.com/deals/2"/>
    <link rel="rights" href="https://movida.example.com/deals/2/rights"/>
    <link rel="metadata" href="https://movida.example.com/deals/2/metadata"/>
    <link rel="granted_requirements" href="https://movida.example.com/deals/2/granted_requirements"/>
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
  <link rel="self" href="https://movida.example.com/deals/2"/>
  <link rel="rights" href="https://movida.example.com/deals/2/rights"/>
  <link rel="metadata" href="https://movida.example.com/deals/2/metadata"/>
  <link rel="granted_requirements" href="https://movida.example.com/deals/2/granted_requirements"/>
</deal>
```

### Deal attributes

* **id** (_mandatory_): Movida internal identifier of the deal.
* **name** (_mandatory_): the name of the deal.
* **external-id** (_optional_): the identifier of the deal in the external system.
* **right-type** (_mandatory_): the type of the rights the deal is composed of. Possible values are "archive" and "catchup".
* **starts** (_optional_): For archive deals, the date from which, the deal applies.
* **ends** (_optional_): For archive deals, the date until which, the deal applies.
* **rights-updated-at** (_read_only_): a timestamp indicating when the rights association with the deal has been updated the last time, in ISO8601 format. Will be nil if there is no rights elements yet. This value is refreshed when:
  * Any granted requirement is added to, updated or removed from the deal
  * Any right is added to, updated or removed from the deal
  