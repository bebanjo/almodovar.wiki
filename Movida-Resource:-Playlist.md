> ***IMPORTANT:*** This resource is not yet available in the API and what's described in this document is tentative and subject to change.

### Introduction

The Playlist resource represents a collection of Playlist Entries, which represent the pieces of
content that should be played in that list.

A Playlist looks like this:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<playlist>
  <id type="integer">10</id>
  <link rel="self" href="https://movida.example.com/api/playlists/10"/>
  <link rel="playlist-entries" href="https://movida.example.com/api/playlists/10/playlist-entries">
</playlist>
```

### Get a Playlist

Playlists are linked in Scheduling resource ([see Movida Scheduling
page](https://github.com/bebanjo/almodovar/wiki/Movida-Resource:-Scheduling) for more information). Like here:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<scheduling>
  <!-- ... -->
  <link rel="playlist" href="https://movida.example.com/api/playlists/10"/>
</scheduling>
```

Follow that resource URL:

```bash
$ curl --digest -u robot_user https://movida.example.com/api/playlists/10
```

Would yield something like:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<playlist>
  <id type="integer">10</id>
  <link rel="self" href="https://movida.example.com/api/playlists/10"/>
  <link rel="playlist-entries" href="https://movida.example.com/api/playlists/11/playlist-entries">
</playlist>
```

### Get a List of Playlist Entries from a Playlist

To get the list of entries of a playlist, the node with the rel attribute identified with the value
"playlist-entries" should be followed:

```bash
$ curl --digest -u robot_user:password https://movida.example.com/api/playlists/10/playlist-entries
```

And would yield something like:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<playlist-entries>
  <playlist-entry>
    <id type="integer">10</id>
    <position>1</position>
    <link rel="self" href="https://movida.example.com/api/playlist-entries/10"/>
    <link rel="playlist" href="https://movida.example.com/api/playlists/13"/>
    <link rel="asset" href="https://movida.example.com/api/asset/23"/>
    <link rel="segment" href="https://movida.example.com/api/segment/2"/>
  </playlist-entry>
  <playlist-entry>
    <id type="integer">11</id>
    <position>2</position>
    <link rel="self" href="https://movida.example.com/api/playlist-entries/10"/>
    <link rel="playlist" href="https://movida.example.com/api/playlists/13"/>
    <link rel="asset" href="https://movida.example.com/api/asset/23"/>
  </playlist-entry>
</playlist-entries>
```

