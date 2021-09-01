All dependencies are installed automatically during setup.

### Non-Built-In
Jepy no longer makes calls with [`requests`](https://pypi.org/project/requests/) directly, it relies on [`quick_rest`](https://github.com/LamerLink/quick_rest) which in turn uses `requests` but does some error handling and provides results in an easily manipulated way. 

To allow conversion of JSON results to XML via `JepyServerResponse.to_xml`, [`dicttoxml`](https://github.com/quandyfactory/dicttoxml) is required.

### Built-In
Jepy also uses a couple built-in Python packages. 
[`JSON`](https://docs.python.org/3/library/json.html) and [`Datetime`](https://docs.python.org/2/library/datetime.html) are used to format output and parse dates/times respectively. 