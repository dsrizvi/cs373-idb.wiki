# Conceptual Data Model
The data model is broken down into three primary entities: **Startups**, **Founders**, and **Cities**

## Startup
The startup class represents a startup or VC firm

Attributes:
* name: The name of the company or VC firm
* location: The name of the City that the company is based out of
* popularity: The interest generated on this company based on user interactions occurring on the API source
* num_founders: The number of Founders that have started the company
* market: The primary market that the company is in (i.e. what sector of business)
* product_desc: Description of the Startup's core business model
* company_url: A link to the Startup's website
* logo_url: A link to the Startup logo

## Founder
The founder class represents a company founder

Attributes:
* name: The name of the company founder
* city_name: The name of the City that the investor or founder works in
* angel_id: The id of the Founder, as represented by the AngelList API. Not displayed, but used for organizational purposes.
* popularity: The interest generated on this founder based on user interactions occurring on the API source
* image_url: URL leading to a picture of this founder
* bio: A description of the founder's work history
* rank: How popular this founder is in relation to other founders
* num_startups: The number of startups this founder has founded

## City:
The city class represents a geographical location that hosts startups and founders

Attributes:
* name: The name of the city
* investor_followers: The amount of interest this City has received from investors based on interactions occurring on the API source
* popularity: The amount of interest this City has received based on user interactions occurring on the API source
* num_companies: The number of Startups hosted in this City
* num_people: The number of Founders hosted in this City

# Relational Model
The relational model includes one additional class: the **Startup_to_founder** class. The Startup_to_founder class exists to facilitate the many to many relationship between the Founder class and the Startup class. The Startup_to_founder class has a many to one relationship with both Founder and Startup, and thus maintains foreign keys to both classes. This allows for efficient storage and retrieval of data that would otherwise have to be stored in multiple places.

# UML Models
The UML models contain only the classes, association, and multiplicity

## Conceptual Model
The concecptual model is not an exact representation of our actual database structure. We ultimately refactored the model slightly for efficiency on the backend.
![](http://yuml.me/f862eb0e)

## Relational Model
This diagram shows the exact representation of our database structure, including the Startup_to_founder class, that facilitates the many to many relationship between Startups and Founders.

![](http://yuml.me/07277599)

# SQLAlchemy
SQLAlchemy was the tool we used to create, populate, and query data from our database. It provides a full suite of well known enterprise-level persistence patterns, designed for efficient and high-performing database access, adapted into a simple and Pythonic domain language

## Creating Tables
Tables are created in SQLAlchemy by defining python objects using a particular syntax. Classes mapped using the Declarative system are defined in terms of a base class which maintains a catalog of classes and tables relative to that base - this is known as the declarative base class. A class using Declarative at a minimum needs a __tablename__ attribute, and at least one Column which is part of a primary key.
'''
class City(Base):
    __tablename__ = 'cities'

    #City attributes
    id = Column(Integer, primary_key=True)
    name = Column(String, nullable=False)
    investor_followers = Column(Integer, nullable=False)
    popularity = Column(Integer, nullable=False)
    num_companies = Column(Integer, nullable=False)
    num_people = Column(Integer, nullable=False)
...
'''
## Forming Relationships
In order to form a valid SQLAlchemy relationship, one must include the foreignkey construct, as the relationship() directive
### One-to-Many
One-to-Many relationships, such as the relationship between City and Startup and City and Founder, require a foreign key in the object that constitutes the "Many" part of the One-to-Many relationship (in this case, in Startup and Founder). Each object involved in the relationship must also contain the relationship() directive.
The foreignkey declaration looks like:
```
city_id = Column(Integer, ForeignKey('cities.id'))
```
And the relationship() directive looks like:
```
city = relationship("City", back_populates="founders")
```
relationship(), tells the Object Relational Model that the startup class itself should be linked to the city class, using the attribute Startup.city.relationship() uses the foreign key relationships between the two tables to determine the nature of this linkage, determining that Startup.city will be one to many.

Note also the "back_populates" attribute, which is assigned to refer to the complementary attribute names. By doing so, each relationship() can make intelligent decision about the same relationship as expressed in reverse.

### Many-to-Many
Startups and Founders constitute a many to many relationship. To build such a relationship, we must have an association class, called "startup_to_founder" in our database, that manages foreign keys to both Startups and Founders. Startup_to_founder actually creates a many to one relationship between itself and Startups and also itself and Founders. By doing so, it can create a row for every link between a Startup and Founder and effectively manage the many to many relationship between them.
```
startup_to_founder = Table("startup_to_founder", Base.metadata,
    Column("startup_id", Integer, ForeignKey("startups.id"), primary_key=True),
    Column("founder_id", Integer, ForeignKey("founders.id"), primary_key=True)
)
``` 
## Querying
Query is the source of all SELECT statements generated by the ORM, both those formulated by end-user query operations as well as by high level internal operations such as related collection loading. It features a generative interface whereby successive calls return a new Query object, a copy of the former with additional criteria and options associated with it.
Here is an example of a query in SQLAlchemy:
```
q = session.query(SomeMappedClass)
```
Query can be modified with different extensions such as all(), count(), exists(), etc...

##Insert and Delete
Before we can query something we will have to insert some data. All models should have a constructor. Constructors are only used by you, not by SQLAlchemy internally so it’s entirely up to the user as to how they are defined.

Inserting data into the database is a three step process:
Create the Python object
Add it to the session
Commit the session
```
>>> me = User('admin', 'admin@example.com')
>>> db.session.add(me)
>>> db.session.commit()
```

Deleting records is very similar. Instead of add(), use delete().
```
>>> db.session.delete(me)
>>> db.session.commit()
```