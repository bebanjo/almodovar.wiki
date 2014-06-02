### Introduction

The Requirement resource describes some high level attributes of a [platform](/bebanjo/almodovar/wiki/Movida-Resource:-Platform), such as the business model, or the territory.

A requirement looks like this:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<requirement>
  <id type="integer">123</id>
  <category>business_model</category>
  <value>SVOD</value>
</requirement>
```

It has two mandatory attributes:

- `category`: the type of requirement
- `value`: the value for that type of requirement

### GET the requirements from a Platform

Given an existing Platform in Movida, just do a GET to the URL to the `requirements` link

As you would expect, just do a GET to /api/platforms:

```
curl --digest -u robot_user https://movida.example.com/api/platforms
```

And:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<platform>
  <name>BeBanjo Movies</name>
  <link rel="requirements" href="https://movida.example.com/api/platforms/1/requirements"/>
  ... 
</platform>
```

```
curl --digest -u robot_user https://movida.example.com/api/platforms/1/requirements
```

And:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<requirements type="array">
  <requirement>
    <id type="integer">10</id>
    <category>business_model</category>
    <value>SVOD</value>
  </requirement>
  <requirement>
    <id type="integer">11</id>
    <category>network</category>
    <value>Disney Channel</value>
  </requirement>
</requirements>
```

