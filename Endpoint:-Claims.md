## Calling the /claims endpoint.
### `all_claims`
To get a list of all claims, use the `all_claims` function with no arguments.
```python
client.all_claims()
```
```
[012345, 012346, 012347, ...]
```
<br><br/>
### `detail_by_claim`
To get detail of one claim, use the `detail_by_claim` function with the sole positional argument as the claim number.
```python
client.detail_by_claim('012345')
```
```
[{'accident_description': 'Wind caused damage to roof.', ..., 'supervisor': 'James, Guy', 'team_assistant': 'Doe, John'}]
```
Note that the dictionary containing the results is in a list. This is because some claims may have multiple parties, and thus will have multiple rows returned as a list of dictionaries.
See the bottom of this page for a full list of fields returned in the dictionary.
<br><br/><br><br/>
### `all_claims_detail`
To get the same detail for all claims, use the `all_claims_detail` function with no arguments.
```python
client.all_claims_detail()
```
```
[{'accident_description': 'Wind caused damage to roof.', ..., 'supervisor': 'James, Guy', 'team_assistant': 'Doe, John'}, {'accident_description': 'Lightning struck chimney.', ..., 'supervisor': 'Adams, Gwen', 'team_assistant': 'Bar, Fred'},  ...]
```