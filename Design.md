The documentation for the publicly available API and our database.

**All of the endpoints are GET requests.**

## API Design
The API is based on the RESTful design paradigm. A RESTful API breaks down a transaction to create a series of small modules, each of which addresses a particular underlying part of the transaction. This modularity provides developers with a lot of flexibility but can also be challenging for developers to design from scratch. REST'S decoupled architecture, and lighter weight communications between producer and consumer, make REST a popular building style for cloud-based APIs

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
            }, 
            ...
        ]
```


### ```>/startups/<id>```
Returns a json object containing the attributes of the given startup.

Sample request:
```GET https://series-z.org/startup/<id>```

```
            {
                "id": "123"
                "name": "Facebook"
                "location": "Menlo Park"
                "follower_count": "123"
                "num_investors": "123"
                "market": "Social"
                "product_desc": "A social network"
                "company_url": "https://facebook.com"
                "logo_url": "https://facebook.com/123"
            }
```

##People

### ```>/people```
Returns a json object containing the list of all people.

Sample request:
```GET https://series-z.org/people```

Result:
```       
        [
            {
                "name": "Mark Zuckerburg"
                "id": "12345",
                ...
            }
        ]
```


### ```>/people/<id>```
Returns a json object containing the attributes of the given person.

Sample request:
```GET https://series-z.org/people/<id>```

```
            {
                    "id": "123"
                    "name": "Mark Zuckerburg"
                    "location": "Menlo Park"
                    "founder": "Yes"
                    "investor": "Yes"
                    "num_companies": "1"
                    "image": "https://facebook.com/zuck"
                    "bio": "A Harvard dropout"
            }
```

##Locations

### ```>/locations```
Returns a json object containing the list of all locations.

Sample request:
```GET https://series-z.org/locations```

Result:
```       
        [
            {
                "id": "123"
                "name": "Sanfrancisco"
            }
            ...
        ]
```

### ```>/locations/<id>```
Returns a json object containing the attributes of the given location.

Sample request:
```GET https://series-z.org/location/<id>```


```
            {
                "id": "123"
                "name": "San Franscisco"
                "investor_followers": "123"
                "followers": "123"
                "num_companies": "123"
                "num_people": "123"      
            }
```

## Database Design

###Scraping

###Database Documentation