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

**Description** - Use this function to get a dump of the important members of the class in a valid-json string format.

**Arguments** - None

**Returns**

 Type         |  Description 
---------- | --------------
 String    |   Takes the dictionary returned from `self.to_dict()` and jsonifies it.

___

**Name** - `to_dict`

**Description** - Returns a dictionary containing the `auth_token` and `caller` members of the class.

**Arguments** - None

**Returns**

 Type      |  Description 
---------- | --------------
 String    |   Takes the dictionary returned from `self.to_dict()` and jsonifies it.

___

**Name** - `get_params_from_url`

**Description** - Returns a dictionary container the key/val pairs from the url (ex `?key=val --> { key : val }`).

**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 url         | string     | no          | The URL to parse for data.


**Returns** 

 Type       |  Description 
----------- | --------------
 Dictionary | Returns a dictionary container the key/val pairs from the url.


___


**Name** - `check_return`


**Description** - This function takes a dictionary returned from a `requests.{get|put|post|delete}()` call and checks it's return code and contents to make sure it did not fail.

**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 r           | dictionary | no          | The dictionary returned from a `requests` call.

**Returns** 

 Type       |  Description 
----------- | --------------
 Dictionary | The same request passed in (or none if the request errored).

___


**Name** - `get`

**Description** - This function lets the caller make a `GET` HTTP request with arbitrary data.

**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 url         | string     | no          | The URL to make the `GET` request to.
 payload     | dictionary | no          | The serializable data you wish to send as data with the request. 

**Returns** 

 Type       |  Description 
----------- | --------------
 Dictionary | The result of the request, already checked for a valid return code.

___


**Name** - `post`


**Description** - This function lets the caller make a `POST` HTTP request with arbitrary data.


**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 url         | string     | no          | The URL to make the `POST` request to.
 payload     | dictionary | no          | The serializable data you wish to send as data with the request. 

**Returns** 

 Type       |  Description 
----------- | --------------
 Dictionary | The result of the request, already checked for a valid return code.

___


**Name** - `put`

**Description** - This function lets the caller make a `PUT` HTTP request with arbitrary data.

**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 url         | string     | no          | The URL to make the `PUT` request to.
 payload     | dictionary | no          | The serializable data you wish to send as data with the request. 

**Returns** 

 Type       |  Description 
----------- | --------------
 Dictionary | The result of the request, already checked for a valid return code.

___



**Name** - `delete`

**Description** - This function lets the caller make a `DELETE` HTTP request with arbitrary data.

**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 url         | string     | no          | The URL to make the `DELETE` request to.
 payload     | dictionary | no          | The serializable data you wish to send as data with the request. 

**Returns** 

 Type       |  Description 
----------- | --------------
 Dictionary | The result of the request, already checked for a valid return code.

___
___

### Praxyk

 **Class** - `praxyk.Praxyk`

 **File** - `praxyk/praxyk.py`

 **Description** - This class is the manager class for all other operations made through this library. The general use case is, make a `Praxyk` object while giving your auth info, which will sign you in with the Praxyk API. Then use your `Praxyk` object to make requests or construct other classes in the Praxyk library through. All classes constructed through a logged-in `Praxyk` object will inherit the stored user credentials.

 **Notes** - This class provides factory functions for the various other classes in this library, it is suggested you use them instead of constructing the other objects yourself.

#### Members

Only what is inherited from `praxyk.PraxykBase`.

#### Functions

**Name** - `Praxyk` (constructor)

**Description** - This constructor lets a user make a `Praxyk` object while simultaneously logging themselves in with the Praxyk API. 

**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 login       | boolean    | yes (default=True) | If true and an auth-token or email+password are provided, we will try to log you in.      
 email       | string     | yes         | The email associated with your Praxyk account.
 password    | string     | yes         | Your Praxyk account password.
 
**Returns** 

Nothing, can possibly throw exception if log-in call fails.


___


**Name** - `login`

**Description** - This function allows a user to login using either an auth-token or email+password.

**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 auth_token  | string     | yes         | Your Praxyk authorization token.
 email       | string     | yes         | The email associated with your Praxyk account.
 password    | string     | yes         | Your Praxyk account password.

**Returns** 

 Type       |  Description 
----------- | --------------
 boolean    | True if log-in was successful.

___


**Name** - `user`

**Description** - This function allows a user to get data on themselves. See the `praxyk.User` class below for more information.

**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 **kwargs    | dict       | yes         | Any other arguments taken by a `praxyk.User` constructor.

**Returns** 

 Type       |  Description 
----------- | --------------
 `praxyk.User`  | a `praxyk.User` object filled with the user's data.


___



**Name** - `transaction`


**Description** - This function allows a user get a `Transaction` object that is already filled with the necessary data to make a request, like a user ID and authorization token. See the `praxyk.Transaction` class below for more details.

**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 trans_id    | int        | yes         | The ID of the transaction you wish to obtain.
 **kwargs    | dict       | yes         | Any other arguments taken by a `praxyk.Transaction` constructor.

`trans_id` is optional, but you will be left with an uninitialized `Transaction` object if it is not given.

**Returns** 

 Type       |  Description 
----------- | --------------
 `praxyk.Transaction`  | a `praxyk.Transaction` object, filled with request meta-data.

___


**Name** - `transactions`

**Description** - This function allows a user get a `Transaction` object that is already filled with the necessary data to make a request, like a user ID and authorization token. See the `praxyk.Transaction` class below for more details.


**Arguments**

  Name       | Type       |   Optional  |  Description 
 ----------- | ---------- | ----------- | ---------------
 trans_id    | int        | yes         | The ID of the transaction you wish to obtain.
 **kwargs    | dict       | yes         | Any other arguments taken by a `praxyk.Transaction` constructor.

`trans_id` is optional, but you will be left with an uninitialized `Transaction` object if it is not given.

**Returns** 

 Type       |  Description 
----------- | --------------
 `praxyk.Transaction`  | a `praxyk.Transaction` object, filled with request meta-data.

___


### User


### Transaction


### Transactions


### Result


### Results


### POD

### POD_OCR

### POD_Face_Detect

### POD_Bayes_Spam