> **Note:** We have new docs! Please make your changes there [bebanjo/docs](https://github.com/bebanjo/docs)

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

> ***NOTE:*** The `metadata` link is a deprecated feature, it is no longer supported and it will be removed soon.

### GET a List of all platforms

As you would expect, just do a GET to /api/platforms:

```
curl --digest -u robot_user https://movida.example.com/api/platforms?pagination=true&per_page=10&page=1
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

You can then follow the links to access their respective schedules.

With pagination enabled, only 50 platforms will be included in each page _by default_. But you can override this by using the `per_page` parameter. The `total-entries` attribute will show the total number of entries and the links `rel="next"` and `rel="prev"` should be used to get to the next and the previous pages.

### Accepted Parameters

- `pagination`: if you want to enable pagination you need to provide a `pagination` parameter with a value of `true`. **Note that by default, pagination is _not_ enabled for this endpoint**.
- `per_page`: the number of elements returned in each page. The maximum value allowed is `200` and the default is `50`. Only effective with pagination enabled.
- `page`: the number of the page you want to get. Only effective with pagination enabled.
