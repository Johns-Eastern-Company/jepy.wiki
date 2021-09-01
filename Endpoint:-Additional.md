## Calling the /additional endpoint.
### `additional`
The `additional` function takes one positional argument, the claim number in question. 
```python
client.additional('012345')
```
The `results` will always be a list of dictionaries.
```python
print(response.auto())
...
[{'claim_number': '012345', 'claim_type': 'Indemnity', 'deductible_amount': '0', 'denied_status': 'No'}, ...]
```
