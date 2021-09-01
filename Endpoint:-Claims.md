## Calling the /claims endpoint.
### `claims`
To get a list of all claims, use the `claims` function with no arguments.
```python
claims = client.claims()
print(claims.auto())
...
[012345, 012346, 012347, ...]
```
<br>

To get detail of one claim, send the claim number as a keyword argument of 'claim_num'.
```python
claim = client.claims(claim_num = '012345')
print(claim.auto())
...
[{'accident_description': 'Wind caused damage to roof.', ..., 'supervisor': 'James, Guy', 'team_assistant': 'Doe, John'}]
```
Note that the dictionary containing the results is in a list. This is because some claims may have multiple parties, and thus will have multiple rows returned as a list of dictionaries.
<br>
To get the same detail information but for all claims, pass the 'detailed_list' keyword argument with a value of True.
```python
claims = client.claims(detailed_list = True)
print(claims.auto())
...
[{'accident_description': 'Wind caused damage to roof.', ..., 'supervisor': 'James, Guy', 'team_assistant': 'Doe, John'}, {'accident_description': 'Lightning struck chimney.', ..., 'supervisor': 'Adams, Gwen', 'team_assistant': 'Bar, Fred'},  ...]
```

### Errors
Note that passing multiple keyword arguments will give an error. Specifying a claim number will automatically provide detailed output, this error is meant to help prevent confusion over trying to get a result and erroneously leaving in an extra argument. Using `JepyServerResponse.auto()` will raise a `ServerError` in this case. 

For example, `client.claims(claim_num = '012345', detailed_list = True).auto()` will result in:
```diff
- lib.jepy_exceptions.ArgumentError: Too many keyword arguments, use only one.
```
