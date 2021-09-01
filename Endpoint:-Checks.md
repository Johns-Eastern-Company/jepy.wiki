## Calling the /checks endpoint.
### `checks`
The `checks` function takes one to three keyword arguments. 
* claim_num
* from_date
* to_date
The dates will be formatted by the `datetime` module automatically.
<br><br/>
### Examples
Checks for a specific claim.
```python
client.checks(claim_num = '012345')
```
Getting all checks after a date.
```python
client.checks(from_date = '20190101')
```
Getting all checks for a claim between two dates.
```python
client.checks(claim_num = '012345', from_date = '20110101', to_date = '20170615')
```
The `results` for all will always be a list of dictionaries.
```
[{'check_amount': 100.50, 'check_num': 0001, ..., 'voided_yn': 'N'}, {'check_amount': 285.75, 'check_num': 0005, ..., 'voided_yn': 'Y'}, ...]
```
### Errors
Note that at least one keyword argument is required, the server will reject calls with no arguments. Using `JepyServerResponse.auto()` will raise a `ServerError` in this case. 

For example, `client.checks().auto()` will result in:
```diff
- jepy.jepy_exceptions.ServerError: ['At least one keyword argument is required.']
```