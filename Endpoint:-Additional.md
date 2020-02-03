## Calling the /additional endpoint.
### `additional`
The `additional` function takes one positional argument, the claim number in question. 
```python
client.additional('012345')
```
Results will always be a list of dictionaries.
```
[{'claim_number': '012345', 'claim_type': 'Indemnity', 'deductible_amount': '0', 'denied_status': 'No'}, ...]
```
