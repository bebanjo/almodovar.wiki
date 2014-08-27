### Introduction

A Platform is something like YouTube. Think of it as a place where videos can be published to. Sometimes these platforms are governed by a set of [requirements](/bebanjo/almodovar/wiki/Movida-Resource%3A-Requirement) (like under what business models it operates, or for what devices), but it is too early to talk about that.

In Movida land, a platform looks like this:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<platform>
  <name>BeBanjo Movies</name>
  <link href="https://movida.example.com/api/platforms/1/schedule" rel="schedule"></link>
  <link rel="draft_schedules" href="https://movida.example.com/api/platforms/1/draft_schedules"/>
  <link rel="requirements" href="https://movida.example.com/api/platforms/1/requirements"/>
  <link rel="metadata" href="https://movida.example.com/api/platforms/1/metadata"/>
  <link rel="outlet" href="https://movida.example.comt/api/outlets/2"/>
</platform>
```

> ***NOTE:*** This resource links can be expanded using the [expand option](https://github.com/bebanjo/almodovar/wiki/Movida-API#the-expand-me-some-nodes-trick).

### GET a List of all platforms

As you would expect, just do a GET to /api/platforms:

```
curl --digest -u robot_user https://movida.example.com/api/platforms
```

And:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<platforms type='array'>
  <platform>
    <name>BeBanjo Movies</name>
    <link href="https://movida.example.com/api/platforms/1/schedule" rel="schedule"></link>
    <link rel="draft_schedules" href="https://movida.example.com/api/platforms/1/draft_schedules"/>
    <link rel="requirements" href="https://movida.example.com/api/platforms/1/requirements"/>
    <link rel="metadata" href="https://movida.example.com/api/platforms/1/metadata"/>
    <link rel="outlet" href="https://movida.example.comt/api/outlets/2"/>
  </platform>
  <platform>
    <name>YouTube</name>
    <link href="https://movida.example.com/api/platforms/2/schedule" rel="schedule"></link>
    <link rel="draft_schedules" href="https://movida.example.com/api/platforms/2/draft_schedules"/>
    <link rel="requirements" href="https://movida.example.com/api/platforms/2/requirements"/>
    <link rel="metadata" href="https://movida.example.com/api/platforms/2/metadata"/>
    <link rel="outlet" href="https://movida.example.comt/api/outlets/3"/>
  </platform>
</platforms>
```

Then follow the links to access their Schedules.