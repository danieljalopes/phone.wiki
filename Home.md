

This intends to be a simple application that uses Spring Boot to create a REST application.
The application is a REST service that manages phone numbers from several countries. 
It has the ability to list phone numbers and add a phone number if it is valid. The validation is performed by a regex exclusive to each country as each country has its own rules.

## Domain Model
The Domain Model follows the next diagram class:

![Phone Diagram Class](https://user-images.githubusercontent.com/6430446/54700635-4e3fed00-4b2b-11e9-8c26-93ab047b3f13.png)


The entity Country is associated to PhoneValidator in order to separate the concern "phone validation" of the Phone and the Country.
The Country is associated with Phone because a Country has many Phone entities.

## Design Patterns
### Builder
Builder is a creational design pattern and is for separating the entity creation process from the entity. It can be found a Builder on every DTO and business model as static inner classes.

### Repository
The Repository Design Pattern is also known as a Data Access Object (DAO). This pattern is responsible for the operations with the persistence layer.
 
### Notification
[Notification](https://martinfowler.com/eaaDev/Notification.html) is a design pattern that allows to communicate errors from inner layers to upper layers. An example of this use is from the "CountryOperationResult<CountryDto> newCountry(CountryDto country)". CountryOperationResult encapsulates the expected result. When the method is used, it has to check if CountryOperationResult brings any errors and act in conform. The way it is implemented allows for the developer to easily to now the returned value of the method and to gather all the errors collected during the operation.

### Service Layer
The [Service Layer](https://martinfowler.com/eaaCatalog/serviceLayer.html) is to implement an use case. It will orchestrate all the operations needed between other resources like database and other services in order to achieve the desired result. 
