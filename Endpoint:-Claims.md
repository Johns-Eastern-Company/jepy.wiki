### Calling the /claims endpoint.

To get a list of all claims, use the `all_claims` function with no arguments.
```python
client.all_claims()

{'results': [012345, 012346, 012347, ...]}
```
<br/>
To get detail of one claim, use the `all_claims` function with the sole positional argument as the claim number.
```python
client.detail_by_claim('012345')
```

Detail of all claims
  ```python
  client.all_claims_detail()
  ```

List of claim numbers
  ```python
  client.all_claims()
  ```