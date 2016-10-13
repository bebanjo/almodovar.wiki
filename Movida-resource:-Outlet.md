> **Note:** We have new docs! Please make your changes there [bebanjo/docs](https://github.com/bebanjo/docs)

### Introduction

An Outlet represents the means by which Movida talks to a particular real Platform.

In Movida land, an outlet looks like this:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<outlet>
  <id type="integer">1</id>
  <name>BeBanjo Movies</name>
  <link rel="self" href="https://movida.example.com/api/outlets/1"/>
  <link rel="platforms" href="https://movida.example.com/api/outlets/1/platforms"/>
</outlet>
```

> ***NOTE:*** This resource links can be expanded using the [expand option](https://github.com/bebanjo/almodovar/wiki/Movida-API#the-expand-me-some-nodes-trick).

### GET a List of all outlets

As you would expect, just do a GET to /api/outlets:

```
curl --digest -u robot_user https://movida.example.com/api/outlets
```

And:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<outlets type='array'>
  <outlet>
    <name>BeBanjo Movies</name>
    <link href="https://movida.example.com/api/outlets/1" rel="self"/>
    <link href="https://movida.example.com/api/outlets/1/platforms" rel="platforms"/>
  </outlet>
  <outlet>
    <name>YouTube</name>
    <link href="https://movida.example.com/api/outlets/2" rel="self"/>
    <link href="https://movida.example.com/api/outlets/2/platforms" rel="platforms"/>
  </outlet>
</outlets>
```

Then follow the links to access their Platforms.

### GET a single Outlet

Just do a GET to the URL of the Outlet:

```
curl --digest -u robot_user https://movida.example.com/api/outlets/1
```

And:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<outlet>
  <name>BeBanjo Movies</name>
  <link href="https://movida.example.com/api/outlets/1" rel="self"/>
  <link href="https://movida.example.com/api/outlets/1/platforms" rel="platforms"/>
</outlet>
```
