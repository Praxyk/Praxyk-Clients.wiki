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

##### Logging In
You can log-in with the Praxyk API using either of the commands below.
```python
import praxyk

# if you don't have an auth token already
prax = praxyk.Praxyk(email='user@praxyk.com', password='tie_my_shoes')

# if you do have an auth token
prax = praxyk.Praxyk(auth_token='2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=')

print str(prax)

>> '{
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
}'

```





### Documentation

Below is the complete documentation for all of the classes in this library. The classes and functions contained below will follow the general design and structure of the API as defined in our API documentation, i.e. `User.get(user_id=4)` performs a request to `api.praxyk.com/users/4`.
