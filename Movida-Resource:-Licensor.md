> **Note:** We have new docs! Please make your changes there [bebanjo/docs](https://github.com/bebanjo/docs)

### Introduction

A Licensor of a given Title is normally the rights owner, the company who is licensing the rights for that particular title. Currently, the Licensor is only informational and it is not required in Movida - the name is the only attribute stored at the moment. This is how it looks like:

```xml
<licensor>
  <id type="integer">5</id>
  <name>Disney</name>
  <link rel="self" href="https://movida.example.com/api/licensors/5"/>
  <link rel="titles" href="https://movida.example.com/api/licensors/5/titles"/>
</licensor>
```

### GET a List of all licensors

As you would expect, just do a to GET /api/licensors:

`$ curl --digest -u robot:password "https://movida.example.com/api/licensors"`

Which would return:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<licensors type="array">
  <licensor>
    <id type="integer">3</id>
    <name>- No licensor -</name>
    <link rel="self" href="http://movida.example.com/api/licensors/3"/>
    <link rel="titles" href="http://movida.example.com/api/licensors/3/titles"/>
  </licensor>
  <licensor>
    <id type="integer">5</id>
    <name>Disney</name>
    <link rel="self" href="http://movida.example.com/api/licensors/5"/>
    <link rel="titles" href="http://movida.example.com/api/licensors/5/titles"/>
  </licensor>
  <licensor>
    <id type="integer">4</id>
    <name>Warner Brothers</name>
    <link rel="self" href="http://movida.example.com/api/licensors/4"/>
    <link rel="titles" href="http://movida.example.com/api/licensors/4/titles"/>
  </licensor>
</licensors>
```

### Finding a specific licensor

If you want to search for a specific licensor, you can try passing the name as a parameter; this might come in handy when you want to create titles associated to an existing licensor.

```
$ curl --digest -u robot:password "https://movida.example.com/api/licensors?name=Disney"
```

Which would return:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<licensors type="array">
  <licensor>
    <id type="integer">5</id>
    <name>Disney</name>
    <link rel="self" href="http://movida.example.com/api/licensors/5"/>
    <link rel="titles" href="http://movida.example.com/api/licensors/5/titles"/>
  </licensor>
</licensors>
```

### Creating a new Licensor

To create a new licensor, just POST the licensor XML to the api/licensors URL. The XML only needs the licensor name:

```
$ cat licensor.xml 
<licensor>
  <name>Paramount</name>
</licensor>
```

Now we post it to the api/licensors:

```
curl --digest -u robot:secret -H "Content-Type: application/xml" -X POST -d @licensor.xml "http://movida.example.com/api/licensors"
```

Which will return the XML of the newly created licensor:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<licensor>
  <id type="integer">6</id>
  <name>Paramount</name>
  <link rel="self" href="http://movida.example.com/api/licensors/6"/>
  <link rel="titles" href="http://movida.example.com/api/licensors/6/titles"/>
</licensor>
```

### The **titles** resource

Notice that each Licensor has a `titles` link, following that link will retrieve all of the Titles for that Licensor. Please note that the titles resource for a Licensor is paginated.
