> ***IMPORTANT:*** This resource is not yet available in the API and what's described in this document is tentative and subject to change.

### Introduction

A Deal provides a way to store all rights information as agreed in a licensing deal, where a set of umbrella rights will be agreed (license windows, business models, devices, platforms, etc.) and a list of features or series with equal or different availability windows will be governed by them.

This is how a Deal looks through the API:

```xml
<deal>
  <id type="integer">123</id>
  <name>Marvel Deal 2013</name>
  <external-id>Marvel2013</external-id>
  <archive_fixed_end>false</archive_fixed_end>
  <archive_starts_on type="datetime">2008-10-01T00:00:00+01:00</archive_starts_on>
  <archive_ends_on type="datetime">2013-10-01T00:00:00+01:00</archive_ends_on>
  <requirements>
    <requirement type="business_model">SVoD</requirement>
    <requirement type="business_model">DTO</requirement>
  </requirements>
  <platform-scope>any</platform-scope>
  <specific-platforms type="array"></specific-platforms>
  <link rel="self" href="https://movida.example.com/api/deals/123"/>
  <link rel="licensor" href="http://movida.example.com/api/licensors/114"/>
</deal>
```
