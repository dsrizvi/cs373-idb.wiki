The documentation for the publicly available API.

**All of the endpoints are GET requests.**

##Startups

### ```>/startups```
Returns a json object containing the list of all startups.

Sample request:
```GET https://series-z.org/startup```

Result:
```       
       [
            {
                "name": "Facebook",
                "id": "12234"
            }, ...
        ]
```