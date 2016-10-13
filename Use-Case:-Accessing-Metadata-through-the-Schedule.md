> **Note:** We have new docs! Please make your changes there [bebanjo/docs](https://github.com/bebanjo/docs)

## Introduction

> **Note:** This example is for Movida accounts that use our Metadata product as well, in this case with the Logiways profile.

The following explains how to access all the schedules of a given Movida account to extract the Metadata of all the titles scheduled.

## 1) Recover the list of platforms.

This is the first step to work out how many schedules there are in place for your accoutn. From the console, the command would be as follows:

    curl --digest -u robot_user https://movida.example.com/api/platforms

This will return an XML with a list of all the current [platforms](https://github.com/bebanjo/almodovar/wiki/Movida-Resource:-Platform), like the following:

    <?xml version="1.0" encoding="utf-8"?>
    <platforms type="array">
      <platform>
        <name>WonderTV (test)</name>
        <link href="https://movida.example.com/api/platforms/120/schedule" rel="schedule"/>
      </platform>
      <platform>
        <name>WonderTV (SVOD)</name>
        <link href="https://movida.example.com/api/platforms/142/schedule" rel="schedule"/>
      </platform>
      <platform>
        <name>WonderTV (TVOD)</name>
        <link href="https://movida.example.com/api/platforms/143/schedule" rel="schedule"/>
      </platform>
    </platforms>

In order to save ourselves one step, though, we are going to ask the URL to show us what the schedule link has already using the expand parameter:

    curl --digest -u robot_user https://movida.example.com/api/platforms?expand=schedule

Which would return:

    <?xml version="1.0" encoding="utf-8"?>
    <platforms type="array">
      <platform>
        <name>WonderTV (test)</name>
        <link href="https://staging-movida.bebanjo.net/api/platforms/120/schedule" rel="schedule">
          <schedule>
            <link href="https://staging-movida.bebanjo.net/api/platforms/120/schedule/schedulings" rel="schedulings"/>
            <link href="https://staging-movida.bebanjo.net/api/platforms/120" rel="platform"/>
          </schedule>
        </link>
      </platform>
      <platform>
        <name>WonderTV (SVOD)</name>
        <link href="https://staging-movida.bebanjo.net/api/platforms/142/schedule" rel="schedule">
          <schedule>
            <link href="https://staging-movida.bebanjo.net/api/platforms/142/schedule/schedulings" rel="schedulings"/>
            <link href="https://staging-movida.bebanjo.net/api/platforms/142" rel="platform"/>
          </schedule>
        </link>
      </platform>
      <platform>
        <name>WonderTV (TVOD)</name>
        <link href="https://staging-movida.bebanjo.net/api/platforms/143/schedule" rel="schedule">
          <schedule>
            <link href="https://staging-movida.bebanjo.net/api/platforms/143/schedule/schedulings" rel="schedulings"/>
            <link href="https://staging-movida.bebanjo.net/api/platforms/143" rel="platform"/>
          </schedule>
        </link>
      </platform>
    </platforms>

## 2) Iterate through the schedules

In order to access the schedules, you would then iterate through each of the schedule nodes, querying all of the links marked as rel=schedulings. Each of those would return another XML that refers to the actual [schedulings](https://github.com/bebanjo/almodovar/wiki/Movida-Resource:-Scheduling) (instances of the titles on the schedule). Note that you must provide a scope - in the example, we are getting everything that is scheduled to go online from the 15th to the 31st of January 2010:

    curl --digest -u robot_user "https://movida.example.com/api/platforms/120/schedule/schedulings?scope=going_online&from=2010-01-15&to=2010-01-31"

This will already return a list of "schedulings" like the one below, which are all the instances of a given title or episode scheduled to be put up on the selected platform. The example shows just two results for clarity:

    <?xml version="1.0" encoding="utf-8"?>
    <schedulings type="array">
      <scheduling>
        <id type="integer">23721</id>
        <put-up type="datetime">2010-01-16T00:00:00+01:00</put-up>
        <take-down type="datetime">2010-01-30T00:00:00+01:00</take-down>
        <scheduling-type>archive</scheduling-type>
        <link href="https://movida.example.com/api/schedulings/23721" rel="self"/>
        <link href="https://movida.example.com/api/title_groups/3562" rel="title_group"/>
        <link href="https://movida.example.com/api/titles/19448" rel="title"/>
        <link href="https://movida.example.com/api/schedulings/23721/assets" rel="assets"/>
        <link href="https://metadata.example.com/api?episode=19448&amp;platform=120" rel="metadata"/>
      </scheduling>
      <scheduling>
        <id type="integer">23722</id>
        <put-up type="datetime">2010-01-17T00:00:00+01:00</put-up>
        <take-down type="datetime">2010-01-31T00:00:00+01:00</take-down>
        <scheduling-type>archive</scheduling-type>
        <link href="https://movida.example.com/api/schedulings/23722" rel="self"/>
        <link href="https://movida.example.com/api/title_groups/3562" rel="title_group"/>
        <link href="https://movida.example.com/api/titles/19449" rel="title"/>
        <link href="https://movida.example.com/api/schedulings/23722/assets" rel="assets"/>
        <link href="https://metadata.example.com/api?episode=19449&amp;platform=120" rel="metadata"/>
      </scheduling>
      ...
    </schedulings>

If you want to see information about the title, you would have to follow the link marked rel=title; if you wanted to extract information about the series that it belongs to, you would have to follow the link marked rel="title_group". You can also do it all in the same call, just by amending the "title" and "title_group" values to the expand parameter as part of the previous command, like so:

    curl --digest -u robot_user "https://movida.example.com/api/platforms/120/schedule/schedulings?scope=going_online&from=2010-01-15&to=2010-01-31&expand=schedulings,title,title_group"

Which would return something like the following (limited to one result, for clarity):

    <?xml version="1.0" encoding="utf-8"?>
    <schedulings type="array">
      <scheduling>
        <id type="integer">23721</id>
        <put-up type="datetime">2010-01-16T00:00:00+01:00</put-up>
        <take-down type="datetime">2010-01-30T00:00:00+01:00</take-down>
        <scheduling-type>archive</scheduling-type>
        <link href="https://movida.example.com/api/schedulings/23721" rel="self"/>
        <link href="https://movida.example.com/api/title_groups/3562" rel="title_group">
          <title-group>
            <id type="integer">3562</id>
            <name>Ghost Whisperer S5</name>
            <external-id>SGHWHS5</external-id>
            <title-group-type>series</title-group-type>
            <season-number>5</season-number>
            <link href="https://movida.example.com/api/title_groups/3562/titles" rel="titles"/>
            <link href="https://movida.example.com/api/title_groups/3562/schedule" rel="schedule"/>
            <link href="https://metadata.example.com/api?series=3562" rel="metadata"/>
          </title-group>
        </link>
        <link href="https://movida.example.com/api/titles/19448" rel="title">
          <title>
            <id type="integer">19448</id>
            <title>E02, Vous Avez Un Nouveau Message</title>
            <name>Vous Avez Un Nouveau Message</name>
            <episode-number type="integer">2</episode-number>
            <external-id>SGHWHS5E2</external-id>
            <link href="https://movida.example.com/api/titles/19448/schedule" rel="schedule"/>
            <link href="https://movida.example.com/api/title_groups/3562" rel="series"/>
            <link href="https://movida.example.com/api/licensors/214" rel="licensor"/>
            <link href="https://metadata.example.com/api?episode=19448" rel="metadata"/>
          </title>
        </link>
        <link href="https://movida.example.com/api/schedulings/23721/assets" rel="assets"/>
        <link href="https://metadata.example.com/api?episode=19448&amp;platform=120" rel="metadata"/>
      </scheduling>
      ...
    </schedulings>

## 3) Recovering the Metadata

Unfortunately and for performance reasons, the "metadata" links cannot be directly expanded since they sit on a different system, and they need to be accessed individually. You would iterate through each of the schedulings accessing the links marked as rel="metadata". Note that both the Scheduling node and the Title and Title Group nodes refer to the metadata; you can choose any of the two (notice that the one at Scheduling level and the one at Title level are actually the same but for a parameter), but we recommend using the one at the Scheduling level since it will save you one step.

    curl --digest -u robot_user https://movida.example.com/api?episode=19448&amp;platform=20

This should return something like this:

    <?xml version="1.0" encoding="UTF-8"?>
    <episode>
      <episode_number type="integer">2</episode_number>
      <title>You've got email!</title>
      <description>Description Text</description>
      <country>Etats Unis</country>
      <genre>Passion / Drame</genre>
      <age type="integer"/>
      <production_date>2005-01-01</production_date>
      <original_title>See No Evil</original_title>
      <keywords/>
      <actors>Jennifer Love Hewitt,David Conrad,Camryn Manheim</actors>
      <directors>John Gray</directors>
      <producers/>
      <generic_fields type="document">
        <document_genre/>
        <format/>
        <iphone_trailer_url/>
        <web_trailer_url/>
        <production_company>Disney</production_company>
        <show_name/>
        <season_number>5</season_number>
        <document_category/>
        <version/>
        <file_size/>
      </generic_fields>
      <input_file>intest.ts</input_file>
      <output_file>outtest.ts</output_file>
      <status_file>statustest.xml</status_file>
      <duration/>
      <link rel="self" href="https://metadata.example.com/api/logiways/series/16/episodes/41"/>
      <link href="https://metadata.example.com/api/logiways/series/16/episodes/41/trailer" rel="trailer"/>
      <link href="https://metadata.example.com/api/logiways/series/16" rel="series"/>
      <link href="https://metadata.example.com/api/logiways/series/16/episodes/41/poster" rel="poster"/>
      <link href="https://metadata.example.com/api/logiways/series/16/episodes/41/thumbnail" rel="thumbnail"/>
    </episode>

And this is how you access the metadata! Note that if you want to access any of the other resources, like the series or the poster, you can use the expand parameter as before. The following example shows how to access the poster and the thumbnail at the same time.

    <?xml version="1.0"?>
    <episode>
      <episode_number type="integer">2</episode_number>
      <title>Vous Avez Un Nouveau Message</title>
      <description>Melinda m&#xE8;ne l'enqu&#xEA;te sur une cha&#xEE;ne d'e-mails qui semble menacer les habitants de Grandview.</description>
      <country>Etats Unis</country>
      <genre>Passion / Drame</genre>
      <age type="integer"/>
      <production_date>2005-01-01</production_date>
      <original_title>See No Evil</original_title>
      <keywords/>
      <actors>Jennifer Love Hewitt,David Conrad,Camryn Manheim</actors>
      <directors>John Gray</directors>
      <producers/>
      <generic_fields type="document">
        <document_genre/>
        <format/>
        <iphone_trailer_url/>
        <web_trailer_url/>
        <production_company>Disney</production_company>
        <show_name/>
        <season_number>5</season_number>
        <document_category/>
        <version/>
        <file_size/>
      </generic_fields>
      <input_file>intest.ts</input_file>
      <output_file>outtest.ts</output_file>
      <status_file>statustest.xml</status_file>
      <duration/>
      <link rel="self" href="https://metadata.example.com/api/logiways/series/6/episodes/41"/>
      <link href="https://metadata.example.com/api/logiways/series/6/episodes/41/trailer" rel="trailer"/>
      <link href="https://metadata.example.com/api/logiways/series/6" rel="series"/>
      <link href="https://metadata.example.com/api/logiways/series/6/episodes/41/poster" rel="poster">
        <image>
          <link href="https://metadata.example.com/api/logiways/series/6/episodes/41" rel="asset"/>
          <link rel="self" href="https://metadata.example.com/api/logiways/series/6/episodes/41/poster"/>
          <url>https://metadata.example.com/posters/normal/missing.png</url>
          <original_url>https://metadata.example.com/posters/original/missing.png</original_url>
        </image>
      </link>
      <link href="https://metadata.example.com/api/logiways/series/6/episodes/41/thumbnail" rel="thumbnail">
        <image>
          <link href="https://metadata.example.com/api/logiways/series/6/episodes/41" rel="asset"/>
          <link rel="self" href="https://metadata.example.com/api/logiways/series/6/episodes/41/thumbnail"/>
          <url>https://metadata.example.com/thumbnails/normal/missing.png</url>
          <original_url>https://metadata.example.com/thumbnails/original/missing.png</original_url>
        </image>
      </link>
    </episode>
