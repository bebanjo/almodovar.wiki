> ***IMPORTANT:*** This resource is not yet available in the API and what's described in this document is tentative and subject to change.

### Introduction

The Playlist resource represents a collection of Playlist Entries, which represent the pieces of
content that should be played in that list.

A Playlist looks like this:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<playlist>
  <id type="integer">10</id>
  <link rel="self" href="http://movida.bebanjo.net/api/playlists/10"/>
  <link rel="playlist-entries" href="http://movida.bebanjo.net/api/playlists/10/playlist-entries">
</playlist>
```

### Get a List of playlists

To return a list of all the playlists of your account, it would go like this:

```bash
$ curl --digest -u robot_user https://movida.example.com/api/playlists
```

And would yield something like:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<playlists type="array">
  <playlist>
    <id type="integer">10</id>
    <link rel="self" href="http://movida.bebanjo.net/api/playlists/10"/>
    <link rel="playlist-entries" href="http://movida.bebanjo.net/api/playlists/11/playlist-entries">
  </playlist>
  <playlist>
    <id type="integer">11</id>
    <link rel="self" href="http://movida.bebanjo.net/api/playlists/11"/>
    <link rel="playlist-entries" href="http://movida.bebanjo.net/api/playlists/11/playlist-entries">
  </playlist>
</playlists>
```
