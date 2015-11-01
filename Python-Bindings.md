Praxyk Python Library
======================

### Overview
To simplify interaction with the Praxyk API, we have written a python library that wraps around it and is free to use. This library allows one to log into their Praxyk account and perform any actions that they would otherwise be able to perform through either our website or raw call to our API. This document outlines the requirements for installing the python bindings, provides documentation for the various components of the library, and ends with some examples of how to use everything.


### Install

To get the latest stable version of the client libraries, use the following commands.

```sh
git clone http://github.com/jhallard/praxyk-clients.git
cd praxyk-clients
```

To install all of the libraries and client scripts, simply run

```sh
./configure
./install
```

If you only want to install the python library

```sh
cd libs/python
./install
```

### Examples

Note that all all objects have associated with them a `caller` dictionary. This dictionary corresponds to the information for the account that owns the authorization-token that is making the calls. When a class is printed (i.e. `print str(praxyk.User)`), this `caller` dictionary will always be printed, but for the sake of brevity, it will only be shown once below and then it's presence in the returns will be implied. 

##### Logging In
You can log-in with the Praxyk API using either of the commands below.
```python
import praxyk

# if you don't have an auth token already
prax = praxyk.Praxyk(email='user@praxyk.com', password='tie_my_shoes')

# if you do have an auth token
prax = praxyk.Praxyk(auth_token='2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=')

print str(prax)
```

**Output**

```sh
{
    "auth_token": "2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=",
    "caller": {
          "transactions_url": "http://api.praxyk.com/v1/transactions/?user_id=20",
          "user_id": "20",
          "name": "Bobby Shaftoe",
          "created_at": "2015-10-22T19:52:25",
          "uri": "http://api.praxyk.com/v1/users/20",
          "active": true,
          "email": "user@praxyk.com"
     }
}
```


#### Getting Your User-Info
You can get information on your account by using the `Praxyk.user()` function. It will return a `praxyk.User` object that contains the auth info you entered upon construction of the `Praxyk` object.
 
```python
import praxyk

# if you don't have an auth token already
prax = praxyk.Praxyk(email='user@praxyk.com', password='tie_my_shoes')

me = prax.user() # me is loaded with user_id and auth_token, but otherwise is empty
me.get()         # performs a call to `GET /users/{user_id}`

print str(me)
```

**Output**

```sh
{
  "user_id": "20",
  "name": "Bobby Shaftoe",
  "active": true,
  "auth_token": "2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=",
  "created_at": "2015-10-22T19:52:25",
  "email": "user@praxyk.com",
  "caller": {"..." : "..."}
}
```


#### Getting Info on a Transaction
You can also get information on a specific transaction right through the `Praxyk` object you've constructed.
 
```python
import praxyk

# if you don't have an auth token already
prax = praxyk.Praxyk(email='user@praxyk.com', password='tie_my_shoes')

# sets up the request with the auth token and transaction id
tran = praxyk.user().transaction(trans_id=45)
                                  
# performs a call to `GET /transactions/45`, fill the Transaction object with
# transaction info
tran.get()

print str(tran)
```

**Output**

```sh
{ 
  "status": "active",
  "size_total_KB": 39.106,
  "uploads_total": 2,
  "name": "bobbies_service_1",
  "service": "pod",
  "finished_at": "2015-10-22T23:02:13",
  "auth_token": "2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=",
  "uploads_failed": 0,
  "command_url": "/v1/pod/ocr/",
  "model": "ocr",
  "user_id": 20,
  "created_at": "2015-10-22T23:00:27",
  "uploads_success": 2,
  "trans_id": "45",
  "caller": {"..." : ".."}
}
```





### Documentation

Below is the complete documentation for all of the classes in this library. The classes and functions contained below will follow the general design and structure of the API as defined in our API documentation, i.e. `User.get(user_id=4)` performs a request to `api.praxyk.com/users/4`.


### PraxykBase


#### Praxyk


#### User


#### Transaction


#### Transactions


#### Result


#### Results


#### POD

#### POD_OCR

#### POD_Bayes_Spam