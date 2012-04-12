### Introduction

The Rendition resource represents _todo_

This is how a Rendition looks through the API:

```xml
<?xml version='1.0' encoding='utf-8' ?>
<rendition>
  <id type="integer">73</id>
  <width type="integer">1280</width>
  <height type="integer">720</height>
  <encoding nil="true"/>
  <color>black_and_white</color>
  <scan>interlaced</scan>
  <bit-rate-minimun nil="true"/>
  <bit-rate-maximum nil="true"/>
  <bit-rate-average nil="true"/>
  <bit-rate-variable type="boolean">false</bit-rate-variable>
  <file-name>wadus.mp4</file-name>
  <file-size type="integer">1073741824</file-size>
  <file-md5>1bbc4c41ea7c9d3a7dc1509727f698b7</file-md5>
  <link rel="self" href="http://movida.example.com/api/renditions/73"/>
  <link rel="file" href="http://example.com/wadus.mp4"/>
  <link rel="audio_tracks" href="http://movida.example.com/api/renditions/73/audio_tracks"/>
  <link rel="subtitles" href="http://movida.example.com/api/renditions/73/subtitles"/>
</rendition>
```

### GET a list for all Renditions for an Asset

Rendition are accessed via an Asset. Inside an Asset, one of the related link nodes identified by the rel attribute: Like here: 

```xml
<?xml version='1.0' encoding='utf-8' ?>
<assets type="array">
  <asset>
    <name>Film</name>
    <link href="http://movida.example.com/api/titles/163/assets/46/metadata" rel="metadata"/>
    <link href="http://movida.example.com/api/assets/46/renditions" rel="renditions"/>
  </asset>
</assets>
```

If we follow that link, we'd fetch the list of all renditions for that asset.

```bash
$ curl —digest -u roboot_user:password http://movida.example.com/api/assets/46/renditions
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<renditions type="array">
  <rendition>
    <id type="integer">73</id>
    <width type="integer">1280</width>
    <height type="integer">720</height>
    <encoding>H264</encoding>
    <color>black_and_white</color>
    <scan>interlaced</scan>
    <bit-rate-minimun>600</bit-rate-minimun>
    <bit-rate-maximum>1200</bit-rate-maximum>
    <bit-rate-average>1000</bit-rate-average>
    <bit-rate-variable type="boolean">false</bit-rate-variable>
    <file-name>wadus.mp4</file-name>
    <file-size type="integer">1073741824</file-size>
    <file-md5>1bbc4c41ea7c9d3a7dc1509727f698b7</file-md5>
    <link rel="self" href="http://movida.example.com/api/renditions/73"/>
    <link rel="file" href="http://example.com/wadus.mp4"/>
    <link rel="audio_tracks" href="http://movida.example.com/api/renditions/73/audio_tracks"/>
    <link rel="subtitles" href="http://movida.example.com/api/renditions/73/subtitles"/>
  </rendition>
  <rendition>
    <id type="integer">74</id>
    <width type="integer">1280</width>
    <height type="integer">720</height>
    <encoding>H264</encoding>
    <color>black_and_white</color>
    <scan>interlaced</scan>
    <bit-rate-minimun>600</bit-rate-minimun>
    <bit-rate-maximum>1200</bit-rate-maximum>
    <bit-rate-average>1000</bit-rate-average>
    <bit-rate-variable type="boolean">false</bit-rate-variable>
    <file-name>wadus.mp4</file-name>
    <file-size type="integer">1073741824</file-size>
    <file-md5>1bbc4c41ea7c9d3a7dc1509727f698b7</file-md5>
    <link rel="self" href="http://movida.example.com/api/renditions/74"/>
    <link rel="file" href="http://example.com/wadus.mp4"/>
    <link rel="audio_tracks" href="http://movida.example.com/api/renditions/74/audio_tracks"/>
    <link rel="subtitles" href="http://movida.example.com/api/renditions/74/subtitles"/>
  </rendition>
</renditions>
```

### Get a specific rendition

This a good way to recover information about a specific rendition. 
 
```bash
$ curl —digest -u roboot_user:password https://movida.example.com/api/renditions/73
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rendition>
  <id type="integer">73</id>
  <width type="integer">1280</width>
  <height type="integer">720</height>
  <encoding>H264</encoding>
  <color>black_and_white</color>
  <scan>interlaced</scan>
  <bit-rate-minimun>600</bit-rate-minimun>
  <bit-rate-maximum>1200</bit-rate-maximum>
  <bit-rate-average>1000</bit-rate-average>
  <bit-rate-variable type="boolean">false</bit-rate-variable>
  <file-name>wadus.mp4</file-name>
  <file-size type="integer">1073741824</file-size>
  <file-md5>1bbc4c41ea7c9d3a7dc1509727f698b7</file-md5>
  <link rel="self" href="http://movida.example.com/api/renditions/73"/>
  <link rel="file" href="http://example.com/wadus.mp4"/>
  <link rel="audio_tracks" href="http://movida.example.com/api/renditions/73/audio_tracks"/>
  <link rel="subtitles" href="http://movida.example.com/api/renditions/73/subtitles"/>
</rendition>
```

Remember you can use the ‘expand me some nodes trick’ if you want to, for instance, find out what is the subtitles and audio_tracks of a particular rendition

```bash
$ curl —digest -u roboot_user:password https://movida.example.com/api/renditions/73?expand=audio_tracks,subtitles
```
This would expand the ‘rel=audio_tracks’ link, and then would also expand the ‘rel=subtitles’ link inside the rendition, yielding something like:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rendition>
  <id type="integer">77</id>
  <width type="integer">1280</width>
  <height type="integer">720</height>
  <encoding nil="true"/>
  <color>black_and_white_and_color</color>
  <scan>interlaced</scan>
  <bit-rate-minimun>600</bit-rate-minimun>
  <bit-rate-maximum>1200</bit-rate-maximum>
  <bit-rate-average>1000</bit-rate-average>
  <bit-rate-variable type="boolean">false</bit-rate-variable>
  <file-name>wadus.mp4</file-name>
  <file-size type="integer">1073741824</file-size>
  <file-md5>1bbc4c41ea7c9d3a7dc1509727f698b7</file-md5>
  <link rel="self" href="http://movida.example.com/api/renditions/77"/>
  <link rel="file" href="http://example.com/wadus.mp4"/>
  <link rel="audio_tracks" href="http://movida.example.com/api/renditions/77/audio_tracks">
    <audio-tracks type="array">
      <audio-track>
        <id type="integer">27</id>
        <language>eng</language>
        <original-version type="boolean">true</original-version>
        <encoding>WMA9</encoding>
        <mix-type>Dolby Digital</mix-type>
        <channels>5.1</channels>
        <link rel="self" href="http://movida.example.com/api/audio_tracks/27"/>
      </audio-track>
    </audio-tracks>
  </link>
  <link rel="subtitles" href="http://movida.example.com/api/renditions/77/subtitles">
    <subtitles type="array">
      <subtitle>
        <id type="integer">16</id>
        <language>eng</language>
        <burnt-in type="boolean">false</burnt-in>
        <for-the-hearing-impaired type="boolean">false</for-the-hearing-impaired>
        <file-name>subtitle.srt</file-name>
        <file-size type="integer">1024</file-size>
        <file-md5>1bbc4c41ea7c9d3a7dc1509727f698b7</file-md5>
        <link rel="self" href="http://movida.example.com/api/subtitles/16"/>
        <link rel="file" href="http://example.com/subtitle.srt"/>
      </subtitle>
    </subtitles>
  </link>
</rendition>
```

### Creating rendition for an asset

For create rendition, you just need to POST a proper XML Rendition representation (similar to the ones you get when fetching an audio track) to the proper URL. That URL can be found in a link whose rel is renditions. 

For example, this POST would create a rendition (we’ll use curl’s @ option, which reads data to be posted from a file):

```bash
cat rendition.xml
```
```xml
<rendition>
  <width type="integer">1280</width>
  <height type="integer">720</height>
  <encoding>H264</encoding>
  <color>black_and_white</color>
  <scan>interlaced</scan>
  <bit-rate-minimun>600</bit-rate-minimun>
  <bit-rate-maximum>1200</bit-rate-maximum>
  <bit-rate-average>1000</bit-rate-average>
  <bit-rate-variable type="boolean">false</bit-rate-variable>
  <file-name>wadus.mp4</file-name>
  <file-size type="integer">1073741824</file-size>
  <file-md5>1bbc4c41ea7c9d3a7dc1509727f698b7</file-md5>
  <link rel="file" href="http://example.com/wadus.mp4"/>
</rendition>
```

```bash
$ curl —digest -u robot_user:password -H "Content-Type: application/xml" -X POST -d @rendition.xml "http://movida.example.com/api/assets/46/renditions""
```
Movida will return the full XML of the rendition just created:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rendition>
  <id type="integer">73</id>
  <width type="integer">1280</width>
  <height type="integer">720</height>
  <encoding>H264</encoding>
  <color>black_and_white</color>
  <scan>interlaced</scan>
  <bit-rate-minimun>600</bit-rate-minimun>
  <bit-rate-maximum>1200</bit-rate-maximum>
  <bit-rate-average>1000</bit-rate-average>
  <bit-rate-variable type="boolean">false</bit-rate-variable>
  <file-name>wadus.mp4</file-name>
  <file-size type="integer">1073741824</file-size>
  <file-md5>1bbc4c41ea7c9d3a7dc1509727f698b7</file-md5>
  <link rel="self" href="http://movida.example.com/api/renditions/73"/>
  <link rel="file" href="http://example.com/wadus.mp4"/>
  <link rel="audio_tracks" href="http://movida.example.com/api/renditions/73/audio_tracks"/>
  <link rel="subtitles" href="http://movida.example.com/api/renditions/73/subtitles"/>
</rendition>
```

### Updating a rendition

As our [[Introduction and Conventions]] suggests, you can update a rendition using PUT request to each rendition URI:

```bash
cat rendition_update.xml
```

```xml
<rendition>
  <width>800</width>
  <height>600</height>
  <encoding>H264</encoding>
  <color>color</color>
  <link rel="file" href="http://example.com/wadus_color.mp4"/>
</rendition>
```

```bash
curl —digest -u robot_user:password -H "Content-Type: application/xml" -X PUT -d @rendition_update.xml "https://movida.example.com/api/renditions/73"
```
As always Movida will return the full XML of the rendition just updated:

```xml
<rendition>
  <id type="integer">73</id>
  <width type="integer">800</width>
  <height type="integer">600</height>
  <encoding>H264</encoding>
  <color>color</color>
  <scan>interlaced</scan>
  <bit-rate-minimun>600</bit-rate-minimun>
  <bit-rate-maximum>1200</bit-rate-maximum>
  <bit-rate-average>1000</bit-rate-average>
  <bit-rate-variable type="boolean">false</bit-rate-variable>
  <file-name>wadus.mp4</file-name>
  <file-size type="integer">1073741824</file-size>
  <file-md5>1bbc4c41ea7c9d3a7dc1509727f698b7</file-md5>
  <link rel="self" href="http://movida.example.com/api/renditions/73"/>
  <link rel="file" href="http://example.com/wadus_color.mp4"/>
  <link rel="audio_tracks" href="http://movida.example.com/api/renditions/73/audio_tracks"/>
  <link rel="subtitles" href="http://movida.example.com/api/renditions/73/subtitles"/>
</rendition>
```

### Deleting a rendition

Also you can delete a rendition using DELETE request to each rendition URI:

```bash
curl —digest -u robot_user:password -X DELETE "https://movida.example.com/api/renditions/73"
```

### Valid Attributes 

* **Field color.** The field color is validated when it's specified. It should be a value within this set 'color', 'colorized', 'black_and_white', 'black_and_white_and_color'.

* **Field scan.** The field scan is validated when it's specified. It should be a value within this set 'interlaced', 'progressive'.

* **Field file-name.** The field file-name is validated when it's specified. It's should be a valid filename without spaces and other special characters like #, $, [], {}, @...

* **Field rel='file'.** This field should be a valid [URI](http://es.wikipedia.org/wiki/Uniform_Resource_Identifier) 
