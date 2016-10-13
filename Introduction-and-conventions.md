> **Note:** We have new docs! Please make your changes there [bebanjo/docs](https://github.com/bebanjo/docs)

# Introduction

## REST APIs

The Movida, Metadata and Sequence APIs are based on REST principles. For a quick introduction on REST check out the [Wikipedia article on REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). You can find some more great resources on REST on our [[REST Resources and Links]] page

Basically, our APIs follow these principles:

- Communication is done over HTTPS
- Each resource has its own URL, which you use to interact with it
- Interaction is done using the basic HTTP verbs:
	-	GET for fetching resources
	- POST for creating resources
	- PUT for updating resources
	- DELETE for deleting resources

- The format used is XML, following some conventions (more on these later). For POST and PUT requests, make sure that the XML is valid and the contents of each node are [properly escaped](http://en.wikipedia.org/wiki/List_of_XML_and_HTML_character_entity_references#Predefined_entities_in_XML)
- Each resource is linked with related resources using the `<link>` tag and its URLs

## Authentication

Our APIs use standard digest authentication ([RFC](http://www.faqs.org/rfcs/rfc2617.html)). In order to use our APIs, a special ‘API user’ (we like to call it Robot user) needs to be created within your Movida or Sequence account. There can be as many robot users as required, so that different parties that need to access the account via the API can all have different logins and passwords.

Note that robot users cannot login to the application via the browser, the same way that normal users will not be able to issue calls to the API.

Authentication will take place with the robot user’s login and password.

If you have [curl](http://curl.haxx.se/) installed, you can try your new robot user credentials on a terminal. Here is how you would do it on a terminal:

```bash
$ curl --digest -u robot_login https://movida.example.com/api
```

where [https://movida.example.com](https://movida.example.com) is the url of the Movida environment you are using.

You should be prompted for a password. Enter it, and if you authenticated correctly, the response should be a valid XML.

### Nonce re-using

Digest Authentication requires a [negotiation with the server to obtain a valid Nonce token](http://tools.ietf.org/html/rfc2617#section-3.2.1). This negotiation makes the communications slower because clientes need to duplicate the requests. In order to leverage the communication and improve the performance our applications support Nonce token re-using for a period of 5 minutes. This way, a valid Nonce obtained from the server can be used during 5 minutes without having to negotiate a new one.

This duration of 5 minutes is a value that we are not planning to change, but in order to make your integration more resilient you could probably implement a fall-back mechanism when using a cached Nonce to automatically get a new one when it has expired.

## Conventions

BeBanjo’s APIs currently return XML and setting an `Accept: application/xml` header in any request made to the APIs is **required**.

All XML elements returned will carry its type as an attribute, except strings. So if there is no “type” attribute on a node, then it is either a string or a single node with children.

Available types are: array, integer, date, datetime, duration, boolean and document.

```xml
<?xml version='1.0' encoding='utf-8' ?>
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
```

There is always one level of depth within each resource (i.e. a ‘scheduling’), so that you can always find its attributes directly underneath its node, except when the type is ‘document’ - in this case it can hold a free form XML, which may vary in its format and depth (see ‘Movida Resource Metadata’ for an example)

Relationships with other resources are declared via the “link” tags, which enables Autodiscovery and Navigability.

### Operations

Each resource has its own URL, which you use to interact with it. There are 4 operations that you can use for a given URL: GET, POST, PUT and DELETE which semantics are, unsurprisingly, fetching, creating, updating or deleting the given resource. Keep in mind that some operations might not be available for some resources. Refer to the specific application API documentation in order to know which are the available operations.

For PUT and POST operations the request must include in its body an XML representation of the resource that follows the same conventions as described above (i.e. the same XML that you fetch with a GET should work with a PUT). It’s also required for these operations the inclusion of a `Content-Type: application/xml` header. Here is an example of a POST curl request:

```bash
$ cat title.xml 
<title>
  <name>13 Assassins</name>
  <external-id>123456</external-id>
  <link rel="licensor" href="http://movida.example.com/api/licensors/4"/>
</title>
$ curl -u robot:yourpassword --digest -H "Content-Type: application/xml" -X POST -d @title.xml "http://movida.example.com/api/titles"
```

## Autodiscovery

Our APIs are auto-discoverable. This means that if you start from the root of either Sequence or Movida, you should be able to make your way through all of the available resources via the urls held in the link nodes.

Of course, you don’t have to (in fact, you shouldn’t) start from the beginning every time. If you know you only need to access, for instance, the schedulings of a particular platform in Movida, you can just go straight to that URL; or if you have to update a particular Sequence Task, you can store that URL as its unique identifier and perform an HTTP PUT to update it.

If you need to remember a specific resource (like a scheduling, or a platform), we encourage you to store its URL as its unique ID, rather than the ID itself.

## Status codes & Errors

BeBanjo APIs return appropriate [HTTP status codes](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) for every request. Additionally, in some error requests, the body of the response might contain a message explaining the problem. But it is the status code and not the body what you should use to know whether a request was successful or not.

### 2xx a.k.a. “Success!”

BeBanjo APIs will return a 2xx status code for any type of requests (GET, POST, PUT or DELETE) that is received, understood, accepted and processed successfully. So, you should consider any request returning a 2xx status code to be successful. 

Even though BeBanjo APIs will return one of the different 2xx status codes depending on the action performed (see the examples below), **you are advised not to couple your code to one of the specific types. Any 2xx code should be considered a successful request**.

Common status codes:

- `200 OK`: This is the standard response for successful requests. BeBanjo API´s will normally return this for successful GET and PUT requests.

- `201 Created`: The request has been fulfilled and resulted in a new resource being created. BeBanjo API´s will normally return this for successful POST requests.

- `202 Accepted`: The request has been accepted for processing, but the processing has not been completed. In some cases, BeBanjo API´s will need to do the requested processing in the background, in those cases (which are noted in the documentation) a 202 code will be returned. 

- `204 No Content`: The server successfully processed the request, but is not returning any content. BeBanjo API´s will normally return this for successful DELETE requests

### 4xx a.k.a. “The request failed and it´s probably _your_ fault”

The 4xx status code will be returned when the request cannot be processed because something is wrong in the request you´re sending. Maybe you didn´t authenticate properly, you´re trying to access to a non-existing resource or you´re trying to create a resource without providing all the mandatory data. The body of the response will normally explain what´s the reason for the request being rejected.

You´ll normally get these errors when developing your integration and testing our APIs. However, in production, if you use our APIs properly, these errors shouldn´t happen. If they do, there´s probably something wrong in the way you´re trying to use BeBanjo API´s. [Find below][1] some advice on how to deal with errors.

Common status codes:

- `400 Bad Request`: The request cannot be fulfilled due to bad syntax. Maybe the body of your request is not valid XML.

- `401 Authorization Required`: The credentials used in the request are missing or invalid. Maybe you´re not using [digest authentication properly][5] or your credentials are wrong.

- `404 Not Found`: The resource can’t be found. The URL you´re using is wrong for some reason. Maybe you´ve got an old link of a resource that no longer exists.

- `405 Method Not Allowed`: the HTTP method is not appropriate. Not every resource support the four operations (GET, POST, PUT, DELETE), if you send a request to a resource that doesn´t support the operation you´re requesting, you´ll get a 405.

- `406 Not Acceptable`: the Accept header that you sent (GET requests) is not supported. Make sure that your requests include a [supported Accept header][3].

- `415 Unsupported Media Type`: the Content-Type header that you sent (POST and PUT requests) is not supported. Make sure that your requests include a [supported Content-Type header][4].

- `422 Unprocessable Entity`: the resource submitted in the request can’t be processed. You might be sending invalid attribute values or validation errors. Check the body of the response for more details.

### 5xx a.k.a. “The request failed and it´s probably _our_ fault”

The 5xx status codes will be returned when your request is apparently valid, but some problem in the server prevented the request from being processed. Maybe some part of our infrastructure is temporarily down, there´s a bug or there are connectivity issues.

These errors are infrequent but they can happen and you should be prepared [to deal with them][1]. BeBanjo´s Support team is immediately notified of each occurrence of any of these errors so that they can take action as soon as possible.

> Please note that when the Movida and Sequence applications are in **maintenance** mode then their APIs will return a 503 status code.

### Dealing with errors and retrying

Since the requests that you send can fail, your production code should be prepared to handle error scenarios gracefully. 

Any operation in BeBanjo APIs is atomic, meaning that each request is either completely processed or not processed at all. In any case, the system always stays in a consistent state. When one of our APIs returns a 4xx or a 5xx error, you can safely assume that nothing has been changed in the system.

If your integration processing includes several operations that need to be requested sequentially, and one of those operations returns an error, in general, you should not continue that processing. We also advise you to setup a logging and/or notification mechanism that will alert you when this happens so you can take action on it.

When debugging a 4xx error, as explained in the section above, you should check the specific status code along with the body of the response to understand what was wrong with the request that you sent. Looking at the documentation page for the specific resource and operation you´re performing can also help you debugging the error. Finally, if you don´t find the reason for the error, you can always get in touch with the BeBanjo Support team at support@bebanjo.com.

If what you´ve got is a 5xx error, even though the BeBanjo Support team will be automatically notified of it, you should also get in touch at support@bebanjo.com. The more information you can provide about the failing request (e.g. URL, type of operation, body, time of the request…) the easier will be for us to help you with the problem.

Some 5xx errors might be returned for transitory circumstances (high load in our servers, connectivity issues…). In order to make your integration code more robust, you may want to implement a retry mechanism. Basically, your code could automatically retry any 5xx failing request a few times before giving up and notifying you.

We kindly ask you to be reasonable when retrying. There´s no point in sending a huge amount of retries in a short period of time. We suggest to wait a few seconds between each retry. One sensible approach would be to follow an exponential delay logic. For example, your code could perform a 1st retry 2 seconds after the first attempt, then a 2nd retry 4 seconds after, then a 3rd retry 16 seconds after and so on. With something like this, four retries should probably be enough. If after all the retries, you keep getting a 5xx error, then your code should give up, stop the processing and notify you.

Please note that you shouldn´t retry 4xx errors. Those are caused because something is wrong with the request, meaning that any retry will always fail again. So, if you decide to implement a retry mechanism, please make sure to only do it for 5xx errors.

### Backwards compatibility

Our API is in constant evolution. Developers who use our APIs can assume their software will continue working while we add new features, provided that **new nodes might be added** to any of the XML representations of our API resources. We commit to not remove information, change its format, or the way it's accessed, unless previously agreed with all our integrators.

[1]:Introduction-and-conventions#dealing-with-errors-and-retrying
[2]:Introduction-and-conventions#authentication
[3]:Introduction-and-conventions#conventions
[4]:Introduction-and-conventions#operations
[5]:Introduction-and-conventions#authentication
