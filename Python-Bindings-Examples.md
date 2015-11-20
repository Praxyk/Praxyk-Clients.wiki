Praxyk Python Library Examples
======================

This document contains examples of how to use the various classes included in this library, and will show you how we intended the library to be used.

 At a high-level, this library tries to emulate the structure of the Praxyk API in a simple python class hierarchy. This is accomplished by designing the classes around the individual routes of the API, which is best shown via an example.

This generic HTTP request
```sh
GET /top_route/sub_route/id?val1=key1&val2=key2
```

Looks like this in our library
```python
top_route.sub_route(id).get(val1=key1, val2=key)
```
 Likewise, instead of dealing with raw-json that is returned from API requests, you are returned classes that represent that same data in a more convenient form. For example, the above call to `top_route.sub_route(id).get(val1=key1, val2=key)` would return a `SubRoute` object with resource ID equal to `id`.

___

All interaction with your Praxyk account happens through the main `praxyk.Praxyk` class. This class takes authorization information upon construction (either an email and password or an auth-token) and logs you in, caching your auth-token in the process for easy use in the future. From this class you can call the various routes, like `results` or `transactions`, and your user and auth info will be pre-stored. 

You are free to construct classes from scratch, but it is recommended that you use the factories provided by the `praxyk.Praxyk` class. This is because  using a factory will cause account and other information to be automatically loaded into the requested object, for instance -

```python
# to get one transaction
tr = praxyk.Transaction(auth_token=XXX, user_id=YYY, trans_id=14).get()
# to get another transaction
tr2 = praxyk.Transaction(auth_token=XXX, user_id=YYY, trans_id=15).get()
# to get a group of transactions
trs = praxyk.Transactions(auth_token=XXX, user_id=YYY, page_size=10, page=2).get()
# .. etc
```

Compare that to using the factory methods in the `Praxyk` class

```python
pr = praxyk.Praxyk(auth_token=XXX) # login one time
tr = pr.transaction(trans_id=14) # auth and user info is auto-loaded from pr object
tr = pr.transaction(trans_id=15) # likewise
trs = pr.transactions(page_size=10, page=2).get()
```

___

**Note** - Note that all all objects have associated with them a `caller` dictionary. This dictionary corresponds to the information for the account that owns the authorization-token that is making the calls. When a class is printed (i.e. `print str(praxyk.User)`), this `caller` dictionary will always be printed, but for the sake of brevity, it will only be shown once below and then it's presence in the returns will be implied. 

___

### Logging In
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
          "user_id": 20,
          "name": "Bobby Shaftoe",
          "created_at": "2015-10-22T19:52:25",
          "uri": "http://api.praxyk.com/v1/users/20",
          "active": true,
          "email": "user@praxyk.com"
     }
}
```

___

#### Getting Your User-Info
You can get information on your account in two ways. The first is just by checking the `caller` field of a `Praxyk` object after logging in. This will contain the info associated with the user who logged in. You can also do this by using the `Praxyk.user()` function. This will return a `praxyk.User` object that contains the auth info you entered upon construction of the `Praxyk` object.
 
```python
import praxyk

# if you don't have an auth token already
prax = praxyk.Praxyk(email='user@praxyk.com', password='tie_my_shoes')

print prax.caller # print the account associated with the auth info

me = prax.user().get() # performs a call to `GET /users/{user_id}`

print me.to_dict()
```

**Output**

```sh
{
   "active": true,
   "created_at": "2015-10-22T19:52:25",
   "email": "user@praxyk.com"
   "name": "Bobby Shaftoe",
   "transactions_url": "http://api.praxyk.com/v1/transactions/?user_id=20",
   "uri": "http://api.praxyk.com/v1/users/20",
   "user_id": 20
}

{
  "active": true,
  "auth_token": "2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=",
  "created_at": "2015-10-22T19:52:25",
  "caller": {"..." : "..."},
  "email": "user@praxyk.com",
  "name": "Bobby Shaftoe",
  "user_id": 20,
}
```

___

#### Getting Info on a Single Transaction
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

___

#### Getting Bulk-Transaction Info
You can query your account for bulk, paginated transaction information. All paginated routes include the following functions 
 * `next_page()`
 * `prev_page()`
 * `first_page()`
 * `last_page()`

To move about the pages of the resource you are requesting. Examples of getting bulk transaction info this way is shown below.
 
```python
import praxyk
import pprint

prax = praxyk.Praxyk(email='user@praxyk.com', password='tie_my_shoes')

# sets up the request with the auth token and transaction id
trs = praxyk.user().transactions(page_size=2)
                                  
# performs a call to `GET /transactions/?user_id=$user_id&page_size=2&page=1`
trs.get()

print len(trs.transactions) #prints 2

print len(trs.page) # prints 1

pprint.pprint([t.to_dict() for t in trs.transactions])

trs.next_page()

pprint.pprint([t.to_dict() for t in trs.transactions])


```

**Output**

```sh
2
1
[ {
    'auth_token': "2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=",
    'caller': {"...":"..."},
    'command_url': u'/v1/pod/ocr/',
    'created_at': u'2015-10-23T18:34:55',
    'finished_at': u'2015-10-23T18:34:59',
    'model': u'ocr',
    'name': 'September Sign-in Sheets',
    'service': u'pod',
    'size_total_KB': 26.09KB,
    'status': u'finished',
    'trans_id': u'5',
    'uploads_failed': 1,
    'uploads_success': 0,
    'uploads_total': 1,
    'user_id': 20
},
 {
    'auth_token': '2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=',
    'caller': {"..." : "..."},
    'command_url': u'/v1/pod/ocr/',
    'created_at': u'2015-10-23T18:38:57',
    'finished_at': u'2015-10-23T18:39:08',
    'model': u'ocr',
    'name': 'Service Agreements, Cambridge MA',
    'service': u'pod',
    'size_total_KB': 24.10,
    'status': u'finished',
    'trans_id': u'8',
    'uploads_failed': 0,
    'uploads_success': 14,
    'uploads_total': 14,
    'user_id': 20
  }
]

[ {
    'auth_token': "2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=",
    'caller': {"...":"..."},
    'command_url': u'/v1/pod/ocr/',
    'created_at': u'2015-10-23T18:34:55',
    'finished_at': None,
    'model': u'ocr',
    'name': 'Service Agreements, Cambridge MA',
    'service': u'pod',
    'size_total_KB': 0.0,
    'status': u'failed',
    'trans_id': u'12',
    'uploads_failed': 2,
    'uploads_success': 0,
    'uploads_total': 2,
    'user_id': 20
},
 {
    'auth_token': '2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=',
    'caller': {"..." : "..."},
    'command_url': u'/v1/pod/ocr/',
    'created_at': u'2015-10-23T18:38:57',
    'finished_at': None,
    'model': u'ocr',
    'name': 'Employee-Contracts-11-6',
    'service': u'pod',
    'size_total_KB': 109.67,
    'status': u'active',
    'trans_id': u'13',
    'uploads_failed': 0,
    'uploads_success': 3,
    'uploads_total': 3,
    'user_id': 20
  }
]


```

___

___

#### Getting The Results of a Transaction
the easiest way to get the results of a transaction is to call the `results()` function of a `praxyk.Transaction` object.
 
```python
import praxyk

# if you don't have an auth token already
prax = praxyk.Praxyk(email='user@praxyk.com', password='tie_my_shoes')

# sets up the request with the auth token and transaction id
tran = praxyk.user().transaction(trans_id=45)
                                  
# performs a call to `GET /transactions/45`, fill the Transaction object with
# transaction info
tran.get()

# calls `GET /results/:transaction_id?page_size=2&page=1
results = tran.results().get()

pprint.pprint(results.to_dict())

for res in result.results :
  pprint.pprint(res.to_dict())
```

**Output**

```sh
{
 'auth_token': u'2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=',
 'caller': {"..." : "..."},
 'first_page': 1,
 'last_page': 1,
 'next_page': None,
 'page': 1,
 'page_size': None,
 'pagination': None,
 'prev_page': None,
 'results': [<result.Result object at 0x7f2e5ea4cf90>,
             <result.Result object at 0x7f2e5ea8dc90>,
             <result.Result object at 0x7f2e5ea8ddd0>],
 'trans_id': u'59'
}

{
 'auth_token': u'2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=',
 'caller': {"..." : "..."},
 'created_at': u'2015-10-26 19:47:53',
 'finished_at': u'2015-10-26 19:47:54',
 'item_name': u'text14.jpg',
 'item_number': 1,
 'prediction': {u'result_string': u'1518 7 7% R\n5. Iwulus 15\xb0 ate 4\n1 1318225 4;,'},
 'size_KB': 232.125,
 'status': u'finished',
 'trans_id': None,
 'user_id': None
}
{
 'auth_token': u'2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=',
 'caller': {"..." : "..."},
 'created_at': u'2015-10-26 19:47:53',
 'finished_at': u'2015-10-26 19:47:54',
 'item_name': u'text13.jpg',
 'item_number': 2,
 'prediction': {u'result_string': u"' _  '\n.  3\u2019.Y%c': \xabU \u201c \u2018\u2018--'\n.' l \u2018 - (K9 \u2018I . ~"},
 'size_KB': 132.363,
 'status': u'finished',
 'trans_id': None,
 'user_id': None
}
{
 'auth_token':  u'2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=',
 'caller': {"..." : "..."},
 'created_at': u'2015-10-26 19:47:53',
 'finished_at': u'2015-10-26 19:47:54',
 'item_name': u'text10.jpg',
 'item_number': 3,
 'prediction': {u'result_string': u'ABCDE FGHI\nZTKLNN OPQR\nSTUVVJXYZ'},
 'size_KB': 25.639,
 'status': u'finished',
 'trans_id': None,
 'user_id': None
}


```

___

#### Making a POD-OCR Request
All of the POD requests are done nearly the same way, you just have to specify which model you want to use upon creation of the pod child class.
 
```python
import praxyk

# if you don't have an auth token already
prax = praxyk.Praxyk(email='user@praxyk.com', password='tie_my_shoes')

# set up the new transaction
pod_ocr = pr.pod(service="ocr")

# make the request to ocr service, get the transaction returned
trans = pod_ocr.post(file_names=['~/test1.jpg', '~/test2.jpg', 'test3.jpg'])

# have the transaction wait for finish/failed state, will check every interval seconds and
# will wait for at most timeout seconds
trans.spin(interval=2, timeout=180)

pprint.pprint(trans)
```

**Output**

```sh
True

{ 
  "status": "active",
  "size_total_KB": 48.106,
  "uploads_total": 3,
  "name": "my_service_12",
  "service": "pod",
  "finished_at": "2015-10-22T23:02:13",
  "auth_token": "2Tdk45msSdkjgpw03sSdc0023Zdj320sXdfoijow34S32josjicwe=",
  "uploads_failed": 0,
  "command_url": "/v1/pod/ocr/",
  "model": "ocr",
  "user_id": 20,
  "created_at": "2015-10-22T23:00:27",
  "uploads_success": 3,
  "trans_id": "46",
  "caller": {"..." : ".."}
}
```

___