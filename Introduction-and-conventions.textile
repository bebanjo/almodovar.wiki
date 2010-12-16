h1. Introduction

h2. REST APIs

Both Movida and Sequence APIs are based on REST principles. For a quick introduction on REST check out the "Wikipedia article on REST":http://en.wikipedia.org/wiki/Representational_State_Transfer. You can find some more great resources on REST on our [[REST Resources and Links]] page

Basically, our APIs follow these principles: 

* Comunication is done over HTTP
* Each resource has its own URL, which you use to interact with it
* Interaction is done using the basic HTTP verbs:
** GET for fetching resources
** POST for creating resources
** PUT for updating resources
** DELETE for deleting resources
* The format used is XML, following some conventions (more on these later)
* Each resource is linked with related resources using the @<link>@ tag and its URLs

h2. Authentication

Our APIs use standard digest authentication ("RFC":http://www.faqs.org/rfcs/rfc2617.html). In order to use our APIs, a special 'API user' (we like to call it Robot user) needs to be created within your Movida or Sequence account. There can be as many robot users as required, so that different parties that need to access the account via the API can all have different logins and passwords.

Note that robot users cannot login to the application via the browser, the same way that normal users will not be able to issue calls to the API. 

Authentication will take place with the robot user's login and password.

If you have "curl":http://curl.haxx.se/ installed, you can try your new robot user credentials on a terminal. Here is how you would do it on a terminal:

bc. $ curl --digest -u robot_login https://movida.example.com/api

where https://movida.example.com is the url of the Movida environment you are using.

You should be prompted for a password. Enter it, and if you authenticated correctly, the response should be a valid XML.

h2. Conventions

All XML elements returned will carry its type, except strings. So if there is no type, it means it is either a string or a single node with children.

Available types are: array, integer, datetime and document

bc. <?xml version='1.0' encoding='utf-8' ?>
<schedulings type='array'>
  <scheduling>
    <id type='integer'>1</id>
    <put-up type='datetime'>2009-12-15T06:00:00Z</put-up>
    <take-down type='datetime'>2010-12-15T06:00:00Z</take-down>
    <scheduling-type>catchup</scheduling-type>
    <link href="http://localhost:3000/api/title_groups/1" rel="title_group"></link>
    <link href="http://localhost:3000/api/titles/1" rel="title"></link>
  </scheduling>
  <scheduling>
    ...
  </scheduling>
</schedulings>

There is always one level of depth within each resource (i.e. a 'scheduling'), so that you can always find its attributes directly underneath its node, except when the type is 'document' - in this case it can hold a free from XML, which may vary in its format and depth (see 'Movida Resource Metadata' for an example) 

Relationships with other resources are declared via the "link" tags, which enables...

h3. Operations

Each resource has its own URL, which you use to interact with it. There are 4 operations that you can use for a given URL: GET, POST, PUT and DELETE which semantics are, unsurprisingly, fetching, creating, updating or deleting the given resource. Keep in mind that some operations might not be available for some resources. Refer to the specific application API documentation in order to know which are the available operations.

For PUT and POST operations the resquest must include in its body a XML representation of the resource that follows the same conventions as described above (i.e. the same XML that you fetch with a GET should work with a PUT). It's also required for these operations the inclusion of a @Content-Type@ header with value @application/xml@

h2. Autodiscovery

Our APIs are auto-discoverable. This means that if you start from the root of either Sequence or Movida, you should be able to make your way through all of the available resources via the urls held in the link nodes.

Of course, you don't have to (in fact, you shouldn't) start from the beginning every time. If you know you only need to access, for instance, the schedulings of a particular platform in Movida, you can just go straight to that URL; or if you have to update a particular Sequence Task, you can store that URL as its unique identifier and perform an HTTP PUT to update it. 

If you need to remember a specific resource (like a scheduling, or a platform), we encourage you to store its URL as its unique ID, rather than the ID itself.