> **Note:** We have new docs! Please make your changes there [bebanjo/docs](https://github.com/bebanjo/docs)

### Introduction

**Note that only Movida accounts with this feature enabled will expose this API**.

A `Credit` resource represents the link between a contributor and one title, title group or brand. Basically, it acknowledges a contributor's role in a piece of content.

Have in mind that the same contributor can be credited more than once for the same "creditable" (title, title group or brand), since the same person may have a role as actor but also as director or producer.

This is how a `Credit` resource looks like in the API:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<credit>
  <id type="integer">1</id>
  <credit-role-name>actor</credit-role-name>
  <character-name>Walt Kowalski</character-name>
  <position type="integer">1</position>
  <link rel="self" href="https://movida.example.com/api/credits/1"/>
  <link rel="contributor" href="https://movida.example.com/api/contributors/3"/>
  <link rel="credit_role" href="https://movida.example.com/api/credit_roles/1"/>
  <link rel="creditable" href="https://movida.example.com/api/titles/1"/>
</credit>
```

Please, refer to the [contributors](https://github.com/bebanjo/almodovar/wiki/Movida-Resource:-Contributor) and [credit roles](https://github.com/bebanjo/almodovar/wiki/Movida-Resource:-Credit-Role) wiki pages for more information.

### Credit attributes

* **id** (_mandatory_): Movida's internal identifier for a credit. It must not be supplied in the creation of the credit, it will be set automatically.
* **credit-role-name** (_read-only_): the name of the role the contributor is being credited for. This is defined as a read-only attribute here just for convenience. Please, follow the `credit_role` link for detailed information on the role. 
* **character-name** (_optional_): the character name for this contributor. Depending on the role, you may want to set a character name for this credit.
* **position** (_optional_): the position of this credit within the list of credits of a piece of content. The value, if provided, must be greater than zero. And if not provided, it will be automatically assigned to the next available position.

### Getting the list of credits of a piece of content

To return a (paginated) list of the credits for a title, title group or brand, you can just follow the "credits" link in any of these resources. For titles, for example, you could issue a GET request like the following:

```bash
$ curl --digest -u robot_user:password https://movida.example.com/api/titles/1/credits
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<credits type="array">
  <credit>
    <id type="integer">1</id>
    <credit-role-name>actor</credit-role-name>
    <character-name>Walk Kowalski</character-name>
    <position type="integer">1</position>
    <link rel="self" href="https://movida.example.com/api/credits/1"/>
    <link rel="contributor" href="https://movida.example.com/api/contributors/3"/>
    <link rel="credit_role" href="https://movida.example.com/api/credit_roles/1"/>
    <link rel="creditable" href="https://movida.example.com/api/titles/1"/>
  </credit>
  <credit>
    <id type="integer">2</id>
    <credit-role-name>director</credit-role-name>
    <character-name></character-name>
    <position type="integer">2</position>
    <link rel="self" href="https://movida.example.com/api/credits/12"/>
    <link rel="contributor" href="https://movida.example.com/api/contributors/3"/>
    <link rel="credit_role" href="https://movida.example.com/api/credit_roles/2"/>
    <link rel="creditable" href="https://movida.example.com/api/titles/1"/>
  </credit>
</credits>
```

In this example you can see how the same contributor, Clint Eastwood, is being credited twice in the same title, with two different roles.

Note that this is a paginated resource. By default, only 50 credits will be included in each page but you can override this default by using the `per_page` parameter described in the next section. The `total-entries` attribute will indicate the total number of entries and the links `rel="next"` and `rel="prev"` should be used to get the next and the previous pages.

#### Accepted Parameters

**per_page** – Number of elements returned in each page. The maximum value allowed is 200 and the default is 50.

### Getting the list of credits of a contributor

If instead of getting the list of credits of a piece of content you want to get all the credits for a specific contributor, you can follow the same approach: visit the "credits" link in any of them or issue a GET request like the following one, for Clint Eastwood:

```bash
$ curl --digest -u robot_user:password https://movida.example.com/api/contributor/3/credits
```

That will return a (paginated) list of all his credits:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<credits type="array">
  <credit>
    <id type="integer">1</id>
    <credit-role-name>actor</credit-role-name>
    <character-name>Walk Kowalski</character-name>
    <position type="integer">1</position>
    <link rel="self" href="https://movida.example.com/api/credits/1"/>
    <link rel="contributor" href="https://movida.example.com/api/contributors/3"/>
    <link rel="credit_role" href="https://movida.example.com/api/credit_roles/1"/>
    <link rel="creditable" href="https://movida.example.com/api/titles/1"/>
  </credit>
  <credit>
    <id type="integer">2</id>
    <credit-role-name>director</credit-role-name>
    <character-name></character-name>
    <position type="integer">2</position>
    <link rel="self" href="https://movida.example.com/api/credits/12"/>
    <link rel="contributor" href="https://movida.example.com/api/contributors/3"/>
    <link rel="credit_role" href="https://movida.example.com/api/credit_roles/2"/>
    <link rel="creditable" href="https://movida.example.com/api/titles/1"/>
  </credit>
</credits>
```

Note that this is a paginated resource too. By default, only 50 credits will be included in each page but you can override this default by using the `per_page` parameter described in the next section. The `total-entries` attribute will indicate the total number of entries and the links `rel="next"` and `rel="prev"` should be used to get the next and the previous pages.

#### Accepted Parameters

**per_page** – Number of elements returned in each page. The maximum value allowed is 200 and the default is 50.

### Getting a specific credit

This operation allows you to recover information about one specific credit:
 
```bash
$ curl --digest -u robot_user:password https://movida.example.com/api/credit/1
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<credit>
  <id type="integer">1</id>
  <credit-role-name>actor</credit-role-name>
  <character-name>Walk Kowalski</character-name>
  <position type="integer">1</position>
  <link rel="self" href="https://movida.example.com/api/credits/1"/>
  <link rel="contributor" href="https://movida.example.com/api/contributors/3"/>
  <link rel="credit_role" href="https://movida.example.com/api/credit_roles/1"/>
  <link rel="creditable" href="https://movida.example.com/api/titles/1"/>
</credit>
```

### Crediting a contributor in a piece of content

To credit an **existing contributor** you just have to POST a payload like the following to the "credits" link of any title, title group or brand. Let's suppose we want to add the almighty Clint Eastwood as _Harry_ in _Dirty Harry_ (title with id 4 in our example):

```bash
cat new_credit_existing_contributor.xml
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<credit>
  <link rel="contributor" href="https://movida.example.com/api/contributors/3" />
  <link rel="credit_role" href="https://movida.example.com/api/credit_roles/1" />
  <character-name>Harry</character-name>
  <position>1</position>
</credit>
```

```bash
$ curl --digest -u robot_user:password -H "Content-Type: application/xml" -X POST -d @new_credit_existing_contributor.xml "https://movida.example.com/api/titles/4/credits"
```

Movida will then return the full XML of our brand new credit, as usual:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<credit>
  <id type="integer">3</id>
  <credit-role-name>actor</credit-role-name>
  <character-name>Harry</character-name>
  <position type="integer">1</position>
  <link rel="self" href="https://movida.example.com/api/credits/3"/>
  <link rel="contributor" href="https://movida.example.com/api/contributors/3"/>
  <link rel="credit_role" href="https://movida.example.com/api/credit_roles/1"/>
  <link rel="creditable" href="https://movida.example.com/api/titles/4"/>
</credit>
```

### Crediting an new contributor in a piece of content

Chances are that you want to credit someone that has not been created as a contributor yet. Good news: you can do it all in just one shot!

Let's suppose here that we want to credit Gillian Anderson as Dana Scully —of course!— in our X-Files brand. Just POST a request with a payload like the following to the "credits" link of the brand:

```bash
cat new_credit_new_contributor.xml
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<credit>
  <link rel="contributor">
    <contributor>
      <full-name>Gillian Anderson</full-name>
      <external-id>gillian-sample-ext-id</external-id>
    </contributor>
  </link>
  <link rel="credit_role" href="https://movida.example.com/api/credit_roles/1" />
  <character-name>Dana Scully</character-name>
  <position>1</position>
</credit>
```

```bash
$ curl --digest -u robot_user:password -H "Content-Type: application/xml" -X POST -d @new_credit_new_contributor.xml "https://movida.example.com/api/brands/1/credits"
```

Movida will reply with the XML of the new credit:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<credit>
  <id type="integer">4</id>
  <credit-role-name>actor</credit-role-name>
  <character-name>Dana Scully</character-name>
  <position type="integer">1</position>
  <link rel="self" href="https://movida.example.com/api/credits/4"/>
  <link rel="contributor" href="https://movida.example.com/api/contributors/4"/>
  <link rel="credit_role" href="https://movida.example.com/api/credit_roles/1"/>
  <link rel="creditable" href="https://movida.example.com/api/brands/1"/>
</credit>
```

This would have create a new contributor and a new credit for it, all within the same request. For further information on the attributes for a `Contributor` resource, please, check this [page](https://github.com/bebanjo/almodovar/wiki/Movida-Resource:-Contributor).

### Updating a credit

As our [[Introduction and Conventions]] page suggests, you can update a credit just by issuing a PUT request to each credit URI. You only need to include those attributes that you wish to update:

```bash
cat credit_update.xml
```

```xml
<credit>
  <character-name>Special Agent Dana Katherine Scully</character-name>
</credit>
```

```bash
curl --digest -u robot_user:password -H "Content-Type: application/xml" -X PUT -d @credit_update.xml "https://movida.example.com/api/credit/4"
```

As always, Movida will return the full XML of the resource just updated:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<credit>
  <id type="integer">4</id>
  <credit-role-name>actor</credit-role-name>
  <character-name>Special Agent Dana Katherine Scully</character-name>
  <position type="integer">1</position>
  <link rel="self" href="https://movida.example.com/api/credits/4"/>
  <link rel="contributor" href="https://movida.example.com/api/contributors/4"/>
  <link rel="credit_role" href="https://movida.example.com/api/credit_roles/1"/>
  <link rel="creditable" href="https://movida.example.com/api/brands/1"/>
</credit>
```

### Deleting a credit

You can also delete a credit by sending a DELETE request to each credit URI:

```bash
curl --digest -u robot_user:password -X DELETE "https://movida.example.com/api/credits/4"
```
