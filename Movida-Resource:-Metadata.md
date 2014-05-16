### Introduction

The Metadata resource represents all of the text fields associated to a title, title group, asset or brand, like synopsis, descriptions, compliance information, etc. Those fields can be configured as readonly and, in that case, the tag will contain an attribute named `readonly` set to "true" (you can see an example above in the tag `rating`).

You can access and update the metadata of a title, title group, asset or brand just by following the `metadata` link of each of these resources.

One very important thing to note is that each account in Movida may have a different set of Metadata fields. These are defined in a template within each account in Movida, so the output when calling this API may vary depending on the account. In fact, if the template changes, the API will also change automatically. This is very important to note when performing an integration; you should not assume the Metadata nodes will always be there or that their name will never change!

An example of a Metadata information could look like the following:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<metadata type='document'>
  <episode-name>Episode 6</episode-name>
  <episode-number>6</episode-number>
  <episode-sort-name>Episode 6</episode-sort-name>
  <genre>documentary</genre>
  <slot-length>00:58:00</slot-length>
  <running-time>00:45:00</running-time>
  <episode-short-description>Lorem ipsum dolor sit amet</episode-short-description>
  <episode-detail>Lorem ipsum dolor sit amet, consectetur adipisicing elit...</episode-detail>
  <source>File</source>
  <rating readonly="true">PG</rating>
</metadata>
```

### Updating Metadata

When you issue a GET request to a title's Metadata URL (e.g. https://movida.example.com/api/titles/11824/metadata), you get something like:

```xml
<metadata type="document">
 <episode-name>Tuesday 25 May</episode-name>
 <episode-sort-name>Tuesday 25 May</episode-sort-name>
 <episode-number>92</episode-number>
 <genre>entertainment</genre>
 <slot-length>01:00:00</slot-length>
 <running-time>00:45:00</running-time>
 <episode-short-description>Daily chat show with Jenna James.</episode-short-description>
 <episode-detail>Daily chat show with Jenna James.</episode-detail>
</metadata>
```

All you have to do to update the Metadata is to send a similar XML to the same URL via a PUT request. You can send the whole document or part of it. Let's say that you wanted to change the "episode number" only, then you would issue a PUT request to the same URL with an XML like the following as the body:

```xml
<metadata type="document">
 <episode-number>99</episode-number>
</metadata>
```

Let's say that you have to update a multi-value metadata field. The process is mostly the same. You would send a PUT request with an XML, but in this case you would include attribute "type=array" in the metadata field. You have to include all values for that field as well, not only those values you want to add. And the order is preserved too:

```xml
<metadata type="document">
  <actors type="array">
    <actor>Leonardo Di Caprio</actor>
    <actor>Jed Bartlett</actor>
    <actor>Cedric Yarbrough</actor>
  </actors>
</metadata>
```