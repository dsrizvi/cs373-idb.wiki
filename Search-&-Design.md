## Search
The search capability simply utilizes SQLAlchemy's query API. Our search page displays the search results broken down by entity. For example, if you search for Uber then you'll get all the data associated with Uber--the founder, the city, and the startup. This way, the searches are contextualized, allowing the user to easily discover all the information we have available for a given search term. SQLAlchemy's powerful ORM model makes easy it contextualize the search because it gives us a simple way to search for all related attributes of a model.

## API Design
**All of the endpoints are GET requests.**
The API is based on the RESTful design paradigm. A RESTful API breaks down a transaction to create a series of small modules, each of which addresses a particular underlying part of the transaction. This modularity provides developers with a lot of flexibility but can also be challenging for developers to design from scratch. REST'S decoupled architecture, and lighter weight communications between producer and consumer, make REST a popular building style for cloud-based APIs

### Base url: ```series-z.org/api```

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
                "popularity": "123"
                "num_founders": "123"
                "market": "Social"
                "product_desc": "A social network"
                "company_url": "https://facebook.com"
                "logo_url": "https://facebook.com/123"
            }
```

##Founders

### ```>/founders```
Returns a json object containing the list of all people.

Sample request:
```GET https://series-z.org/founder```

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


### ```>/founders/<id>```
Returns a json object containing the attributes of the given person.

Sample request:
```GET https://series-z.org/founders/<id>```

```
            {
                    "id": "123"
                    "name": "Mark Zuckerburg"
                    "city_name": "Menlo Park"
                    "angel_id": "123"
                    "popularity": 100
                    "image_url": "https://facebook.com/zuck"
                    "bio": "A Harvard dropout"
                    "rank": 1
                    "num_startups": 123
            }
```

##Cities

### ```>/cities```
Returns a json object containing the list of all locations.

Sample request:
```GET https://series-z.org/cities```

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

### ```>/cities/<id>```
Returns a json object containing the attributes of the given city.

Sample request:
```GET https://series-z.org/city/<id>```


```
            {
                "id": "123"
                "name": "San Franscisco"
                "investor_followers": "123"
                "popularity": "123"
                "num_companies": "123"
                "num_people": "123"      
            }
```