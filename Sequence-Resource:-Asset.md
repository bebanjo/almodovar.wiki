h1. Sequence Resource: Asset

h2. Introduction

"Assets" are each of the materials that need to be in place or that must be received in order for a job to be processed. Here is what its XML looks like:

bc. <asset>
  <type-name>feature_film</type-name>
  <status>pending</status>
  <link href="https://sequence.bebanjo.net/api/work_areas/40/jobs/27188/assets/44804" rel="self"></link>
  <link href="https://sequence.bebanjo.net/api/work_areas/40/jobs/27188" rel="job"></link>
</asset>

h2. Available Attributes

h3. Type Name (type-name)

_String: Read/Write_

This is the name of the asset. It can be any string (like a Material ID, for instance), although there are a few generic asset names that the system will recognize, which are:

* feature_film 
* trailer 
* making_of 
* box_art 
* metadata 
* subtitles 
* music_cue_sheets 
* transcript

Sequence will recognize these generic strings and will translate them appropriately to English or Spanish, depending what language you use when accessing the application via the browser.

h3. Status (status)

_String: Read/Write_

This is the status of a specific asset. It can be in one of these 4 states:

* *pending*: This is the initial state of an asset, when it has not been marked as received yet.
* *received*: When an asset is marked as 'received'
* *claimed*: When an asset is running late and it is specifically requested to the content provider, the status will be 'claimed'. This normally happens when issuing an email request through Sequence. 
* *expecting_replacement*: When an asset has been received and it is faulty, the operator can choose to request a new one; the status then turns to 'expecting_replacement'

h2. Resources of an Asset

An asset belongs to a [[Sequence Resource: Job]]. It has no child resources.

h2. Creating an Asset

In order to add an asset to a specific Job, it is necessary to issue a POST request to the assets list of a Job. The URL for the request would look something like this:

bc. https://sequence.example/api/work_areas/10/jobs/27188/assets

The attributes that can be used to create an Asset are:

* type-name (required)
* status (optional)

Here is an example using curl:

bc. curl --digest -u robot_user -H "Content-Type: application/xml" -d @asset.xml https://sequence.example/api/work_areas/10/jobs/27188/assets

This line would issue a POST request to the URL specified at the end using digest authentication. It is also setting the HTTP header “Content-Type: application/xml” (required) and is sending the contents of the file “asset.xml” as the body of the request. This is what the body of the POST request should look like:

bc. <asset>
  <type-name>S12340001</type-name>
</asset>

If successfully created, the response will be the complete XML of the new job with an HTTP status code of 200:

bc. <asset>
  <type-name>S12340001</type-name>
  <status>pending</status>
  <link href="https://sequence.example/api/work_areas/10/jobs/27188/assets/44809" rel="self"></link>
  <link href="https://sequence.example/api/work_areas/10/jobs/27188" rel="job"></link>
</asset>

h2. Updating an Asset

To update an Asset, it is necessary to issue a PUT request to the URL of a given Asset. The body of the request should contain the XML of the Asset with the changed attributes. Note that not all attributes must be included – it would be enough to include the attributes that we wish to update.

The following example updates the status of the previous Asset. Note how the URL used now is the one that uniquely identifies the Asset:

bc. curl --digest -u robot_user -H "Content-Type: application/xml" -X PUT -d @asset_update.xml https://sequence.example/api/work_areas/10/jobs/27188/assets/44809

This is what the body of the request would contain:

bc. <asset>
  <status>received</status>
</asset>

If the request is successful, it should return the updated Asset XML and a status code of 200:

bc. <asset>
  <type-name>S12340001</type-name>
  <status>received</status>
  <link href="https://sequence.example/api/work_areas/10/jobs/27188/assets/44809" rel="self"></link>
  <link href="https://sequence.example/api/work_areas/10/jobs/27188" rel="job"></link>
</asset>

h2. Deleting an Asset

In order to Delete an Asset, it is only necessary to issue a DELETE request to the Asset URL, like so:

bc. curl --digest -u robot_user -H "Content-Type: application/xml" -X DELETE https://sequence.bebanjo.net/api/work_areas/40/jobs/27188/assets/44809

The response should be a 204 (No content) HTTP Status code, with no body.