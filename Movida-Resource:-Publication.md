### Introduction

A Publication is the resource that represents the fact that a Scheduling's metadata has been (or wants to be) published in its platform.

A published Publication looks like this:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<publication>
  <id type="integer">33</id>
  <success type="boolean">true</success>
  <action>publish</action>
  <published-at type="datetime">2008-10-01T00:00:00+01:00</published-at>
  <payload>
  <![CDATA[
  <?xml version="1.0" encoding="UTF-8"?>
  <adi:ADI2 xmlns="http://www.cablelabs.com/2006-05-05/Shared" ...>
    <adi:AddMetadataAsset type="Title" product="VOD" groupProviderID="orange.com" ...>
      ...
    </adi:AddMetadataAsset>
  </adi:ADI2>
  ]]>
  </payload>
  <link href="http://movida.example.com/api/publication/33" rel="self"/>
  <link href="http://movida.example.com/api/schedulings/14" rel="scheduling"/>
</publication>
```