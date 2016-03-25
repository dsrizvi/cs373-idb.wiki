# Conceptual Data Model
The data model is broken down into three primary entities: **Companies**, **People**, and **Regions**

## Company
The company class represents either a startup or VC firm

Attributes:
* name: The name of the company or VC firm
* location: The Region that the company is based out of
* follower_count: The interest generated on this company based on user interactions occurring on the API source
* num_investors: The number of People that have invested in the company
* market: The primary market that the company is in (i.e. what sector of business)

## Person
The person class represents either an investor or a company founder

Attributes:
* name: The name of the investor or founder
* location: The Region that the investor or founder works in
* investor: A boolean indicating whether or not this Person has invested in other Companies
* founder: A boolean indication whether or not this Person has founded a Company
* num_companies: The number of Companies that this person has invested in our founded

## Region:
The region class represents a geographical location that hosts companies and people

Attributes:
* name: The name of the region
* investor_followers: The amount of interest this Region has received from investors based on interactions occurring on the API source
* followers: The amount of interest this Region has received based on user interactions occurring on the API source
* num_companies: The number of Companies hosted in this Region
* num_people: The number of People hosted in this Region 

# Relational Model
The relational model includes one additional class: the **Connection** class. The Connection class exists to facilitate the many to many relationship between the Person class and the Company class. The Connection class has a many to one relationship with both Person and Company, and thus maintains foreign keys to both classes. This allows for efficient storage and retrieval of data that would otherwise have to be stored in multiple places.

# UML Models
The UML models contain only the classes, association, and multiplicity

## Conceptual Model
The concecptual model is not an exact representation of our actual database structure. We ultimately refactored the model slightly for efficiency on the backend.
![](http://yuml.me/ae0ff9f5)

## Relational Model
This diagram shows the exact representation of our database structure, including the Connection class, that facilitates the many to many relationship between People and Company.
![](http://yuml.me/1fc95bbf)
