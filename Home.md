# Data Service

This service stores and provides all the information regarding the users. The stored information contains: the personal information of the users (e.g. name, surname, birthdate, etc.) and the a list of medical measurment (e.g. the height, the weight, etc.).

This service exposes a series of method to read and update these information through a *SOAP* interface.

Look at: [https://service01-dataservice.herokuapp.com/ws/data_service?wsdl](https://service01-dataservice.herokuapp.com/ws/data_service?wsdl) for the WSDL document.

## API documentation:

- listPeople():

Return the list of available people in the database including the current health state.

***

- getPerson(long **id**)

This method returns a specific person filtered by the id.

*Input parameters:*

- **id**: the id of the person to search.

***

- register(Person p):

Takes as input a [Person](#person) a stores it in the database.

*Input parameters:*
- **p**: the person which will be saved.

***

- updatePerson(Person **p**):

This method updates an already existing [Person](#person).

*Input parameters:*

- **p**: the Person to update.

***

- deletePerson(long **idPerson**):

This methods delete a [Person](#person) from the database and return the corresponding ID.

*Input parameters:*

- **idPerson**: the of the person which will be deleted.


## Objects description:

- <a name="person"></a> **Person**