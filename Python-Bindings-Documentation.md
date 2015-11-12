Praxyk Python Library Documentation
======================


### Documentation

Below is the complete documentation for all of the classes in this library. The classes and functions contained below will follow the general design and structure of the API as defined in our API documentation, i.e. `User.get(user_id=4)` performs a request to `api.praxyk.com/users/4`.


### PraxykBase

 * file - `praxyk/base.py`
 * description - This is the base class for all other classes in the Praxyk python library. It serves to hold data and functions that are common to all classes of the library. Examples of this are base url's for routing, pre-set http headers, and functions for return error checking. This class also contains a struct that stores the user's authorization info.

##### Members

  Name        |      Type          |    Description
------------- | ------------------ | ---------------------
 headers      |  dictionary        | Contains the default `Application/json` headers.
 auth_token   |  string             | The Praxyk authorization token returned from logging-in through the API.
 caller       |  dictionary         | Contains information about the Praxyk user who is logged in.
 local        |  boolean            | If true we look for and use an API server on localhost.
 port         |  integer            | localhost port to access (only used if `local` is set to `True`)

##### Functions

  Name        |      Arguments          |  Returns           |   Description
------------- | ----------------------- | ------------------ | -------------
`to_json`     | None                    | String             | This function calls the internal `to_dict()` function and jsonifies the result.
`to_dict`     | None                    | Dictionary    | Takes the important members of the class and returns them in a single dictionary.
`get_params_from_url` | URL : string    | Dictionary     | Extracts the `?key=val` arguments from a URL string. 
`check_return` | request : Dictionary   | Dictionary  | Takes a result returned from a `requests.{put|post|get|delete} request and validates the return code.
`get`         | URL : string, Payload : Dictionary | Result : Dictionary | Performs an HTTP GET request at the given URL with the given payload.
`post`         | URL : string, Payload : Dictionary | Result : Dictionary | Performs an HTTP POST request at the given URL with the given payload.
`put`         | URL : string, Payload : Dictionary | Result : Dictionary | Performs an HTTP PUT request at the given URL with the given payload.
`delete`         | URL : string, Payload : Dictionary | Result : Dictionary | Performs an HTTP DELETE request at the given URL with the given payload.

#### Praxyk


#### User


#### Transaction


#### Transactions


#### Result


#### Results


#### POD

#### POD_OCR

#### POD_Bayes_Spam