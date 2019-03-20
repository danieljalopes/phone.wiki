Welcome to the phone wiki!

This intends to be a simple application that uses Spring Boot to create a REST application.
The application is a REST service that manages phone numbers from several countries. 
It has the ability to list phone numbers and add a phone number if it is valid. The validation is performed by a regex exclusive to each country as each country has its own rules.

### Domain Model
The Domain Model follows the next diagram class:

![Phone Diagram Class](https://user-images.githubusercontent.com/6430446/54700635-4e3fed00-4b2b-11e9-8c26-93ab047b3f13.png)


The entity Country is associated to PhoneValidator in order to separate the concern "phone validation" of the Phone and the Country.
The Country is associated with Phone because a Country has many Phone entities.

