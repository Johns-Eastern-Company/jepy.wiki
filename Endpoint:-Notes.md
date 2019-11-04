## Calling the /notes endpoint.
### `note_by_claim`
The `note_by_claim` function takes one positional argument, the claim number in question. 
```python
client.note_by_claim('012345')
```
Results will always be a list of dictionaries.
```
[{'claim_number': '012345', 'note_text': 'Spoke with claimant today...', 'note_user': 'Jackson, Steve', 'utc_note_date': '2019-09-10T13:05:37.000-05:00Z'}, ...]
```
