> **Note:** We have new docs! Please make your changes there [bebanjo/docs](https://github.com/bebanjo/docs)

### Introduction

The Segment resource represents a portion of an Asset.

In Movida land, a Segment looks like this:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<segment>
  <id type="integer">245</id>
  <external-id>AB123</external-id>
  <position>2</position>
  <start>00:00:10.234</start>
  <end>00:01:20.333</end>
  <link rel="self" href="https://movida.example.com/api/segments/245"/>
  <link rel="asset" href="https://movida.example.com/api/assets/123"/>
</segment>
```

### Segment attributes

* **id** (_mandatory_): Movida internal identifier of the segment.
* **external-id** (_optional_): the identifier of the segment in a external system.
* **position** (_optional_): Position of the segment within the asset. If none is given, the last position will be assigned.
* **start** (_optional_): timecode representing the beginning of the segment. Mandatory only if **end** is present and it should be lesser than the **end**.
* **end** (_optional_): timecode representing the end of the segment. Mandatory only if **start** is present and it should be greater than the **start**.

### Get a List of all segments of an Asset

Segments are accessed via an Asset. Refer to the [Movida Resource: Asset
page](https://github.com/bebanjo/almodovar/wiki/Movida-Resource%3A-Asset) to find out how to access
to an Asset. Inside an Asset, one of the related link nodes is the segments node, identified by the
rel attribute. Like here:

```xml
<asset>
  <!-- ... -->
  <link rel="segments" href="https://movida.example.com/api/assets/123/segments"/>
</asset>
```

If we follow that link, we can fetch the list of all segments for that asset.

```bash
$ curl --digest -u robot_user:password https://movida.example.com/api/assets/123/segments
```

```xml
<?xml version='1.0' encoding='utf-8' ?>
<segments type="array">
  <total-entries>2</total-entries>
  <segment>
    <id type="integer">245</id>
    <external-id>AB123</external-id>
    <position>1</position>
    <start>00:00:10.100</start>
    <end>00:01:20.355</end>
    <link rel="self" href="https://movida.example.com/api/segments/245"/>
    <link rel="asset" href="https://movida.example.com/api/assets/123"/>
  </segment>
  <segment>
    <id type="integer">246</id>
    <external-id>AB124</external-id>
    <position>2</position>
    <start>00:01:20.211</start>
    <end>00:03:23.333</end>
    <link rel="self" href="https://movida.example.com/api/segments/246"/>
    <link rel="asset" href="https://movida.example.com/api/assets/123"/>
  </segment>
</segments>
```

This is a paginated resource.

### Creating segments for an Asset

To create segments, you just need to POST proper XML segment representation (similar to the ones you
get when fetching a segment) to the segments URL of an asset. That URL can be found in a link which
'rel' attribute equals to 'segments'.

For example, this POST would create an segment (we’ll use curl’s @ option, which reads data to be posted from a file):

```bash
$ cat segment.xml

<segment>
  <external-id>AB123</external-id>
  <position>3</position>
  <start>00:02:10</start>
  <end>00:03:20</end>
</segment>
```

```bash
$ curl -u robot_user:password --digest -H "Content-Type: application/xml" -X POST -d @segment.xml
"https://movida.example.com/api/assets/123/segments"
```

Movida will return the full XML of the segment just created:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<segment>
  <id type="integer">246</id>
  <external-id>AB123</external-id>
  <position>3</position>
  <start>00:02:10.000</start>
  <end>00:03:20.000</end>
  <link rel="self" href="https://movida.example.com/api/segments/246"/>
  <link rel="asset" href="https://movida.example.com/api/assets/123"/>
</segment>
```

### Updating a segment

You can update segments issuing a PUT request to the URL of a given segment, as the following example
illustrates. This example only updates the segments’s start timecode.

```bash
$ cat segment.xml 
<segment>
  <start>00:02:20.123</start>
</segment>
```
Now we send the XML as the body of a PUT request to the segments’s URL

```bash
$ curl -u robot_user:password --digest -H "Content-Type: application/xml" -X PUT -d @segments.xml
"https://movida.example.com/api/segments/246"
```

The PUT request would return the updated XML of the segment:

```xml
<segment>
  <id type="integer">246</id>
  <external-id>AB123</external-id>
  <start>00:02:20.123</start>
  <end>00:03:20.345</end>
  <link rel="self" href="https://movida.example.com/api/segments/246"/>
  <link rel="asset" href="https://movida.example.com/api/assets/123"/>
</segment>
```

### DELETE a segment of an asset

The following example shows how to destroy a particular segment. Only a DELETE HTTP request to its URL is required:

```bash
$ curl -u robot_user:password --digest -H "Content-Type: application/xml" -X DELETE
"https://movida.example.com/api/segments/246"
```

The DELETE request doesn’t return anything, as that segment is now gone.

Deleting an segment won't have any side-effect on linked resources such as the parent asset.
