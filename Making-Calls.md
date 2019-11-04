### Making Calls

The API answers calls by dumping results into a JSON file with one of three keys. Jepy handles these as follows:
  *	Results - Returns a dictionary keyed as 'results', value will be a list of dicts.
  *	Message - Like results, this returns a dictionary keyed as 'message', the value is a message from the server that is not an error. Most often this means no results were found.
  *	Error - Raises an exception. Usually indicates authentication failed, the request syntax is bad, or the server is down.

Let's look at an example. we'll extract some information running the `detail_by_claim` command.
```python
>>> from jepy import Jepy
>>> creds = {'user_id': '0123456789', 'password': '0123456789876543210'}
>>> client = Jepy(**creds)
>>> call = client.detail_by_claim('012345')
>>> for i in call: print(f"Status: {i['claim_status']}, Description: {i['accident_description']}")
...
Status: Reopened, Description: Wind caused damage to roof.
```

See the endpoints wiki for more information on what type of calls can be made.