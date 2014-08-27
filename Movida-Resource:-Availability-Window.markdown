### Introduction

An Availability Window, a.k.a Right Window, is the period where the current company has granted rights to schedule a Title in one or several Platforms. Availability Windows are the result of applying a Right to each of its affected Titles.

This is how an Availability Window looks through the API:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<availability-window>
  <id type="integer">7381</id>
  <from type="datetime">2008-10-01T00:00:00+01:00</from>
  <to type="datetime">2013-09-30T23:59:59+01:00</to>
  <link href="http://movida.example.com/api/availability_windows/7381" rel="self"/>
  <link href="http://movida.example.com/api/titles/10" rel="title"/>
  <link href="http://movida.example.com/api/availability_windows/7381/platforms" rel="platforms"/>
</availability-window>
```

> ***NOTE:*** This resource links can be expanded using the [expand option](https://github.com/bebanjo/almodovar/wiki/Movida-API#the-expand-me-some-nodes-trick).

### GET the list of availability windows of a title

Availability windows are accessed via a Title. Refer to the [[Movida Resource: Title]] page to find out how to access a Title. Inside a Title, one of the related link nodes is the availability windows node, identified by the `rel` attribute. Like here:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<title>
  <!-- ... -->
  <link href="http://movida.example.com/api/titles/10/availability_windows" rel="availability_windows"/>
  <!-- ... -->
</title>
```

If we follow that link, we'd fetch the list of all availability windows for that title.

```bash
$ curl --digest -u robot_user http://movida.example.com/api/titles/10/availability_windows
```

```xml
<availability-windows type="array">
  <availability-window>
    <id type="integer">7381</id>
    <from type="datetime">2008-10-01T00:00:00+01:00</from>
    <to type="datetime">2013-09-30T23:59:59+01:00</to>
    <link href="http://movida.example.com/api/availability_windows/7381" rel="self"/>
    <link href="http://movida.example.com/api/titles/10" rel="title"/>
    <link href="http://movida.example.com/api/availability_windows/7381/platforms" rel="platforms"/>
  </availability-window>
  <availability-window>
    <id type="integer">7382</id>
    <from type="datetime">2010-11-01T00:00:00+01:00</from>
    <to type="datetime">2011-11-30T23:59:59+01:00</to>
    <link href="http://movida.example.com/api/availability_windows/7382" rel="self"/>
    <link href="http://movida.example.com/api/titles/10" rel="title"/>
    <link href="http://movida.example.com/api/availability_windows/7382/platforms" rel="platforms"/>
  </availability-window>
</availability-windows>
```

### GET a specific availability window

We can also fetch a specific window if we have its URL:

```bash
$ curl --digest -u robot_user http://movida.example.com/api/availability_windows/7381
```

```xml
<availability-window>
  <id type="integer">7381</id>
  <from type="datetime">2008-10-01T00:00:00+01:00</from>
  <to type="datetime">2013-09-30T23:59:59+01:00</to>
  <link href="http://movida.example.com/api/availability_windows/7381" rel="self"/>
  <link href="http://movida.example.com/api/titles/10" rel="title"/>
  <link href="http://movida.example.com/api/availability_windows/7381/platforms" rel="platforms"/>
</availability-window>
```