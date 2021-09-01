Version 1.0.0 has brought some changes that will break compatibility in existing scripts.

## Server Status
Running `print(Jepy())` will no longer provide server status. This has been moved to a isolated function to reduce confusion. Import `status` from the package and then use it, `print(status())`.
```python
from jepy import status
print(status())
```

## Responses
Requests now return a `JepyServerResponse` object which inherits from the `quick_rest.ServerResponse` object. This object has methods that allow you to easily manipulate data. 

A convenience method, `JepyServerResponse.auto`, has been added to this class to allow scripts to be updated easily.

Here is an example of accessing results from the legacy wrapper:
```python
>>> from jepy import Jepy
>>> creds = {'user_id': '0123456789', 'password': '0123456789876543210'}
>>> client = Jepy(**creds)
>>> call = client.claims(claim_num = '012345')
>>> for i in call: print(f"Status: {i['claim_status']}, Description: {i['accident_description']}")
...
Status: Reopened, Description: Wind caused damage to roof.
```
Simply appending `.auto()` to `call = client.claims(claim_num = '012345')` will keep this working exactly as is.
```python
>>> from jepy import Jepy
>>> creds = {'username': '0123456789', 'password': '0123456789876543210'}
>>> client = Jepy(**creds)
>>> call = client.claims(claim_num = '012345').auto()
>>> for i in call: print(f"Status: {i['claim_status']}, Description: {i['accident_description']}")
...
Status: Reopened, Description: Wind caused damage to roof.
```
As mentioned above, this change was made because a `JepyServerResponse` object has methods that allow easy exporting of data to csv, txt, xml, and more. Additionally, encoding and other items can be set directly on the objects, or even on the client itself which will then pass to every `JepyServerResponse` it returns.

## Client Instantiation 
While compatibility is not broken yet on this, it is worth mentioning that using `'user_id'` will raise a warning now. This should be set to `'username'` as it will be removed in a future release.

Previously:
```python
>>> from jepy import Jepy
>>> creds = {'user_id': '0123456789', 'password': '0123456789876543210'}
>>> client = Jepy(**creds)
```
After version 1.0.0:
```python
>>> from jepy import Jepy
>>> creds = {'username': '0123456789', 'password': '0123456789876543210'}
>>> client = Jepy(**creds)
```