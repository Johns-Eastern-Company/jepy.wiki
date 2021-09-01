## Calling the /notes endpoint.
### `notes`
The `notes` function takes one positional argument, the claim number in question. The `results` will always be a list of dictionaries.
```python
notes = client.notes('012345')
print(notes.auto())
...
[{'claim_number': '012345', 'note_text': 'Spoke with claimant today...', 'note_user': 'Jackson, Steve', 'utc_note_date': '2019-09-10T13:05:37.000-05:00Z'}, ...]
```
