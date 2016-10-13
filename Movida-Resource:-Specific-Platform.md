> **Note:** We have new docs! Please make your changes there [bebanjo/docs](https://github.com/bebanjo/docs)

### Introduction

The Specific Platform resource is used to specify the specific platforms right applies to. If the relationship is empty, the right applies to all the platforms of the company.

In Movida, a Specific Platform will look like this:

```xml
<specific-platform>
  <id type="integer">1</id>
  <link rel="self" href="https://movida.example.com/api/specific_platforms/1"/>
  <link rel="platform" href="http://movida.example.com/api/platforms/3"/>
</specific-platform>
```

### Listing all specific platforms of a right

Specific Platforms are accessed via the right they belong to. Refer to the corresponding resource page, i.e [Movida Resource: Right page](https://github.com/bebanjo/almodovar/wiki/Movida-Resource:-Right) to find out how to access a Right.

Inside a Right, one of the related link nodes is the `specific_platforms` node, identified by the `rel` attribute. 

Example for a Right:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<right>
  <!-- ... -->
  <link rel="specific_platforms" href="http://movida.example.com/api/rights/13/specific_platforms"/>
  <!-- ... -->
</right>
```

If we follow that link we can fetch the list of all specific platforms for that right.

```bash
$ curl --digest -u robot_user:password http://movida.example.com/api/rights/13/specific_platforms
```

```xml
<specific_platforms type="array">
  <specific_platform>
    <id type="integer">10</id>
    <link rel="self" href="https://movida.example.com/api/specific_platforms/10"/>
    <link rel="platform" href="http://movida.example.com/api/platforms/3"/>
  </specific_platform>
  <specific_platform>
    <id type="integer">11</id>
    <link rel="self" href="https://movida.example.com/api/specific_platforms/11"/>
    <link rel="platform" href="http://movida.example.com/api/platforms/2"/>
  </specific_platform>
</specific_platforms>
```
