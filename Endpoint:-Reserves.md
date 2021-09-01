## Calling the /reserves endpoint.
### `reserves`
The `reserves` function is largely similar to the `checks` function, however the dates specified for the reserve function are the loss dates of the queried claims. Like the `checks` function, it takes one to three keyword arguments. 
* claim_num
* from_date
* to_date
The dates will be formatted by the `datetime` module automatically.
<br><br/>
### Examples
Reserve information for a specific claim.
```python
client.reserves(claim_num = '012345')
```
Getting all reserve data for all claims with loss dates after 01/01/2019.
```python
client.reserves(from_date = '20190101')
```
All reserve data for claims with loss dates between two dates.
```python
client.reserves(from_date = '20110101', to_date = '20170615')
```
The `results` for all will always be a list of dictionaries.
```python
print(response.auto())
...
[{'claim_number': '012345', 'incurred_expense': 5000.0, 'incurred_indemnity': 15000.0, ..., 'reserve_total': 3500.50}, {'claim_number': '012346', 'incurred_expense': 1050.0, 'incurred_indemnity': 500.0, ..., 'reserve_total': 9500.0}, ...]
```

### Errors
Note that at least one keyword argument is required, the server will reject calls with no arguments.

For example, `client.reserves()` will result in:
```diff
- lib.jepy_exceptions.ServerError: ['At least one keyword argument is required.']
```