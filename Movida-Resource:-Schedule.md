### Introduction

The Schedule contains all the scheduled titles for a given title, title_group or platform. 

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

Also if you would want to browse the whole schedule for many platforms at once, you would be able to do it from the root resource (https://movida.bebanjo.net/api/schedule). This time, the schedule is not scoped like in the examples above.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<schedule>
  <link rel="schedulings" href="https://staging-movida.bebanjo.net/api/schedule/schedulings"/>
</schedule>
```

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

> ***NOTE:*** This resource links can be expanded using the [expand option](https://github.com/bebanjo/almodovar/wiki/Movida-API#the-expand-me-some-nodes-trick), except for the case of the full schedule (`/api/schedule/`), where expansion of the `schedulings` link is disabled:

```xml
<link href="https://staging-movida.bebanjo.net/api/schedule/schedulings" rel="schedulings"/>
``` 