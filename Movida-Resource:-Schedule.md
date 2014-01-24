### Introduction

The Schedule is a very special resource. It contains all of the 'schedulings' or scheduled titles for a given title, title_group or platform. It will (not currently available) be accessible in itself, so that you can browse the schedule for many platforms at once.

This is how the schedule, as seen from a platform looks:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<schedule>
  <link href="https://movida.example.com/api/platforms/1/schedule/schedulings" rel="schedulings"></link>
  <link href="https://movida.example.com/api/platforms/1" rel="platform"></link>
</schedule>
```

This is how it would look, if you would access the schedule of a title group:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<schedule>
  <link href="https://movida.example.com/api/title_groups/181/schedule/schedulings" rel="schedulings"></link>
  <link href="https://movida.example.com/api/title_groups/181" rel="title_group"></link>
</schedule>
```

And finally, from a title:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<schedule>
  <link href="https://movida.example.com/api/titles/578/schedule/schedulings" rel="schedulings"></link>
  <link href="https://movida.example.com/api/titles/578" rel="title"></link>
</schedule>
```

Notice how, in each case, it references its "scope"; whether you are looking at the schedule of a platform, a title or a title group.

Most of the time you access the Schedule it will be to take a look at its 'Schedulings'. Remember you can use the 'expand' parameter in the same request to obtain the 'Schedulings' in the same response.

```
$ curl --digest -u bapi http://movida.example.com/api/titles/578/schedule?expand=schedulings
```

Would yield something like:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<schedule>
  <link href="https://movida.example.com/api/titles/578/schedule/schedulings" rel="schedulings">
    <schedulings type="array">
    ...
    </schedulings>
  </link>
  <link href="https://movida.example.com/api/titles/578" rel="title"></link>
</schedule>
```