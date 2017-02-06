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