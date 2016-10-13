> **Note:** We have new docs! Please make your changes there [bebanjo/docs](https://github.com/bebanjo/docs)

### Introduction

A Brand is the higher level entity in the hierarchy of the Movida's Catalog. If a Series is generally a season, a Brand is the entity that groups the Series for all the seasons of the same show. For example, a Brand called "The Wire" will contain the Series "The Wire S1", "The Wire S2", etc…

This is how a Brand looks through the API:

```xml
<brand>
  <id type="integer">123</id>
  <name>The Wire</name>
  <external-id>TW</external-id>
  <tags>Drama,Action</tags>
  <link rel="self" href="https://movida.example.com/api/brands/123"/>
  <link rel="series" href="https://movida.example.com/api/brands/123/series"/>
  <link rel="metadata" href="https://movida.example.com/api/brands/123/metadata"/>
  <link rel="images" href="https://movida.example.com/api/brands/123/images"/>
  <link rel="licensor" href="https://movida.example.com/api/licensor/352"/>
</brand>
```

### Brand attributes

* **id** (_mandatory_): Movida internal identifier of the brand. It shouldn't be provided in the creation of the resource, because Movida will assign that value.
* **external-id** (_optional_): the identifier of the brand in the external system. If provided, it has to be unique in the scope of the company.
* **name** (_mandatory_): the name of the brand. This name must be **unique** for your company: so two brands cannot have the same name.
* **tags** (_optional_): the list of tags separated by commas of the brand.

### GET a list of all brands in the current account

Brands are linked from the root of the API, through the link identified with the `rel="brands"` attribute:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<movida>
  <!-- ... -->
  <link rel="brands" href="https://movida.example.com/api/brands">
</movida>
```

Following that link, we can fetch the list of brands in the current account.

```bash
$ curl --digest -u robot_user:password https://movida.example.com/api/brands
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<brands>
  <total-entries>2120</total-entries>
  <link rel="next" href="https://movida.bebanjo.net/api/brands?page=1"/>
  <link rel="prev" href="https://movida.bebanjo.net/api/brands?page=3"/>
  <brand>
    <id type="integer">123</id>
    <name>The Wire</name>
    <external-id>TW</external-id>
    <tags>Drama,Action</tags>
    <link rel="self" href="https://movida.example.com/api/brands/123"/>
    <link rel="series" href="https://movida.example.com/api/brands/123/series"/>
    <link rel="metadata" href="https://movida.example.com/api/brands/123/metadata"/>
    <link rel="images" href="https://movida.example.com/api/brands/123/images"/>
    <link rel="licensor" href="https://movida.example.com/api/licensor/352"/>
  </brand>
  <brand>
    <id type="integer">124</id>
    <name>Mad Men</name>
    <external-id>MM</external-id>
    <tags>Drama,Action</tags>
    <link rel="self" href="https://movida.example.com/api/brands/124"/>
    <link rel="series" href="https://movida.example.com/api/brands/124/series"/>
    <link rel="metadata" href="https://movida.example.com/api/brands/124/metadata"/>
    <link rel="images" href="https://movida.example.com/api/brands/124/images"/>
    <link rel="licensor" href="https://movida.example.com/api/licensor/353"/>
  </brand>
  <!-- ... -->
<linear-schedulings>
```

Note that this is a paginated resource. By default, only 50 Brands will be included in each page but you can override this default by using the `per_page` parameter described in the next section. The `total-entries` attribute will indicate the total number of entries and the links `rel="next"` and `rel="prev"` should be used to get the next and the previous pages.

#### Accepted Parameters

You can filter the list of Brands returned using the following parameters:

**external_id** – It will return only the Brand with the given External ID (if any).

**per_page** – Number of elements returned in each page. The maximum value allowed is 200 and the default is 50.

### GET a single Brand given its URL

The `self` link of a Brand contains a URL that will allow us to fetch that individual Brand:

```bash
$ curl --digest -u robot_user:password https://movida.example.com/api/brands/123
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<brand>
  <id type="integer">123</id>
  <name>The Wire</name>
  <external-id>TW</external-id>
  <tags>Drama,Action</tags>
  <link rel="self" href="https://movida.example.com/api/brands/123"/>
  <link rel="series" href="https://movida.example.com/api/brands/123/series"/>
  <link rel="metadata" href="https://movida.example.com/api/brands/123/metadata"/>
  <link rel="images" href="https://movida.example.com/api/brands/123/images"/>
  <link rel="licensor" href="https://movida.example.com/api/licensor/352"/>
</brand>
```

### Create a new Brand

To create a Brand, you just need to POST the proper XML representation of a Brand (similar to the ones you get when fetching) to the URL that you can find in the link `rel="brands"` of the root of the API.

For example, this POST would create a Brand: (we’ll use curl’s @ option, which reads the data that is to be posted to the URL from a file)

```bash
$ cat payload.xml
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<brand>
  <id type="integer">125</id>
  <name>Breaking Bad</name>
  <external-id>BB</external-id>
  <tags>Drama,Action</tags>
  <link rel="licensor" href="https://movida.example.com/api/licensor/354"/>
</brand>
```

Note that the licensor URL must be of one licensor that already exists in the system, licensor URL is optional. See how to create licensors in the [[Movida Resource: Licensor]] page.

```bash
$ curl --digest -u robot_user:password -H "Content-Type: application/xml" -X POST -d @payload.xml "https://movida.example.com/api/brands"
```
Movida will return the full XML of the Brand just created:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<brand>
  <id type="integer">125</id>
  <name>Breaking Bad</name>
  <external-id>BB</external-id>
  <tags>Drama,Action</tags>
  <link rel="self" href="https://movida.example.com/api/brands/125"/>
  <link rel="series" href="https://movida.example.com/api/brands/125/series"/>
  <link rel="metadata" href="https://movida.example.com/api/brands/125/metadata"/>
  <link rel="images" href="https://movida.example.com/api/brands/125/images"/>
  <link rel="licensor" href="https://movida.example.com/api/licensor/354"/>
</brand>
```

### Updating a Brand

You can update an existing Brand sending a PUT request to the URL of the Brand (that you can get from its link `rel="self"`). You only need to include those attributes of the Brand that you wish to update:

```bash
$ cat payload.xml
```
```xml
<?xml version="1.0" encoding="UTF-8"?>
<brand>
  <name>Breaking Good</name>
</brand>
```

```bash
$ curl --digest -u robot_user:password -H "Content-Type: application/xml" -X PUT -d @payload.xml "https://movida.example.com/api/brands/126"
```
Movida will return the full XML of the Brand just updated:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<brand>
  <id type="integer">126</id>
  <name>Breaking Good</name>
  <external-id>BB</external-id>
  <tags>Drama,Action</tags>
  <link rel="self" href="https://movida.example.com/api/brands/125"/>
  <link rel="series" href="https://movida.example.com/api/brands/125/series"/>
  <link rel="metadata" href="https://movida.example.com/api/brands/125/metadata"/>
  <link rel="images" href="https://movida.example.com/api/brands/125/images"/>
</brand>
```

### Deleting a Brand

You can also delete a Brand using a DELETE request to the Brand URL:

```bash
$ curl --digest -u robot_user:password -X DELETE "https://movida.example.com/api/brands/126"
```

Note that deleting a Brand won't delete its series in cascade. Those series will keep existing but they won't belong to any Brand.
