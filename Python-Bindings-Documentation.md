Praxyk Python Library Documentation
======================


### Documentation

Below is the complete documentation for all of the classes in this library. In general, there exists a class for each top-level route in the API. So there is a `User` class for the `/users/` route, a `Transaction` class for the `/transactions/X` route, etc. All classes that make HTTP requests derive from the `PraxykBase` class. All classes that correspond to paginated routes (`/transactions/` and `/results/`) derive from the `Paginated` class which offers common pagination-related functionality.

### Index
Links to each of the classes documented are given below.

 * [PraxykBase](#praxykbase)
 * [Praxyk](#praxyk)
 * [User](#user)
 * [Transaction](#transaction)
 * [Transactions](#transactions)
 * [Result](#result)
 * [Results](#results)
 * [POD](#pod)
 * [POD_OCR](#pod_ocr)
 * [POD_Face_Detect](#pod_face_detect)

___
___

### PraxykBase

 **Class** - `praxyk.PraxykBase`

 **File** - `praxyk/base.py`

 **Description** - This is the base class for all other classes in the Praxyk python library. It serves to hold data and functions that are common to all classes of the library. Examples of this are base url's for routing, pre-set http headers, and functions for return error checking. This class also contains a struct that stores the user's authorization info.

 **Notes** - As this is this base class for all other classes that make requests, the functions and members shown below are available through all child members of this class.

#### Members

  Name        |      Type          |    Description
------------- | ------------------ | ---------------------
 headers      |  dictionary        | Contains the default `Application/json` headers.
 auth_token   |  string             | The Praxyk authorization token returned from logging-in through the API.
 caller       |  dictionary         | Contains information about the Praxyk user who is logged in.
 local        |  boolean            | If true we look for and use an API server on localhost.
 port         |  integer            | localhost port to access (only used if `local` is set to `True`)

#### Functions

___

**Name** - `to_json()`

**Arguments** - None

**Returns**

 Type         |  Description 
---------- | --------------
 String    |   Takes the dictionary returned from `self.to_dict()` and jsonifies it.

**Description** - Use this function to get a dump of the important members of the class in a valid-json string format.

___

**Name** - `to_dict`

**Arguments** - None

**Returns**

 Type      |  Description 
---------- | --------------
 String    |   Takes the dictionary returned from `self.to_dict()` and jsonifies it.


**Description** - Returns a dictionary containing the `auth_token` and `caller` members of the class.

___

**Name** - `get_params_from_url`

**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 url         | string     | no          | The URL to parse for data.


**Returns** 

 Type       |  Description 
----------- | --------------
 Dictionary | Returns a dictionary container the key/val pairs from the url.

**Description** - Returns a dictionary container the key/val pairs from the url (ex `?key=val --> { key : val }`).

___


**Name** - `check_return`

**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 r           | dictionary | no          | The dictionary returned from a `requests` call.

**Returns** 

 Type       |  Description 
----------- | --------------
 Dictionary | The same request passed in (or none if the request errored).

**Description** - This function takes a dictionary returned from a `requests.{get|put|post|delete}()` call and checks it's return code and contents to make sure it did not fail.

___


**Name** - `get`

**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 url         | string     | no          | The URL to make the `GET` request to.
 payload     | dictionary | no          | The serializable data you wish to send as data with the request. 

**Returns** 

 Type       |  Description 
----------- | --------------
 Dictionary | The result of the request, already checked for a valid return code.

**Description** - This function lets the caller make a `GET` HTTP request with arbitrary data.

___


**Name** - `post`


**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 url         | string     | no          | The URL to make the `POST` request to.
 payload     | dictionary | no          | The serializable data you wish to send as data with the request. 

**Returns** 

 Type       |  Description 
----------- | --------------
 Dictionary | The result of the request, already checked for a valid return code.

**Description** - This function lets the caller make a `POST` HTTP request with arbitrary data.

___


**Name** - `put`


**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 url         | string     | no          | The URL to make the `PUT` request to.
 payload     | dictionary | no          | The serializable data you wish to send as data with the request. 

**Returns** 

 Type       |  Description 
----------- | --------------
 Dictionary | The result of the request, already checked for a valid return code.

**Description** - This function lets the caller make a `PUT` HTTP request with arbitrary data.

___



**Name** - `delete`


**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 url         | string     | no          | The URL to make the `DELETE` request to.
 payload     | dictionary | no          | The serializable data you wish to send as data with the request. 

**Returns** 

 Type       |  Description 
----------- | --------------
 Dictionary | The result of the request, already checked for a valid return code.

**Description** - This function lets the caller make a `DELETE` HTTP request with arbitrary data.

___
___

### Praxyk


### User


### Transaction


### Transactions


### Result


### Results


### POD

### POD_OCR

### POD_Face_Detect

### POD_Bayes_Spam