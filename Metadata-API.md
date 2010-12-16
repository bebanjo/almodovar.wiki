h2. Introduction

This page includes documentation regarding the available APIs for BeBanjo's new metadata product. Currently, the new Metadata product acts as an extension to Movida, and the way to access the metadata is via the Movida APIs. The following is an example of requesting a title when the account is configured to use the new Metadata product:

bc. curl --digest -u metadata_testing "https://movida.example.com/api/titles/19430"

Would yield something like this:

bc. <?xml version='1.0' encoding='utf-8' ?>
<title>
  <id type='integer'>19430</id>
  <title>E01, Les Exilés</title>
  <name>Les Exilés</name>
  <episode-number type='integer'>1</episode-number>
  <external-id>SLOSTS5E1</external-id>
  <link href="https://movida.example.com/api/titles/19430/schedule" rel="schedule"></link>
  <link href="https://movida.example.com/api/title_groups/3561" rel="series"></link>
  <link href="https://movida.example.com/api/licensors/214" rel="licensor"></link>
  <link href="https://metadata.example.com/api?episode=19430" rel="metadata" />
</title>

Notice how the URL for the metadata node is pointing to a different hostname. If we request that URL:

bc. $ curl --digest -u metadata_testing "https://staging-metadata.bebanjo.net/api?episode=19430"

Returns the list of available metadata representations or profiles. In this example, only one metadata profile is included, but depending on how the account is configured, multiple representations of the Metadata might be available

bc. <?xml version="1.0" encoding="UTF-8"?>
<metadata>
  <link href="https://staging-metadata.bebanjo.net/api/logiways/series/13/episodes/99" rel="logiways"/>
</metadata>

To learn about each of the profiles, follow the links below.

h3. Profiles.

* [[Metadata API: Logiways profile]] 