# Data Service

This service stores and provides all the information regarding the users. The stored information contains: the personal information of the users (e.g. name, surname, birthdate, etc.) and the a list of medical measurement (e.g. the height, the weight, etc.). I also provides the information about the weather forecast in the area where the user live. In order to provide the weather information, this service performs a series of REST call to the [https://openweathermap.org/api](https://openweathermap.org/api) service.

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

- **idPerson**: the ID of the person which will be deleted.

***

- getPersonByUsername(String **username**):

This method returns a [Person](#person) filtered by the username. the username is unique in db.

*Input parameters:*
- **username**: the username of the person.

***

- getPersonByTelegramUsername(String **username**):

This method returns a [Person](#person) filtered by the telegram username. The telegram username is unique in db

*Input parameters:*
- **username**: the username of the person.

***
- getPersonByTelegramId(String **telegramId**):

This method searches retrieves a [Person](#person) by its Telgram id. The Telegram id is unique in the DB:

*Input parameters:*
- **telegramId**: the Telegram ID of the person.

***

- getCurrentHealth(long **idPerson**):

This method returns the current health profile of a person. The health profile is encapsulated in a [CurrentHealth](#current) object.

*Input parameters:*

- **idPerson**: the ID of the person.

***

- saveMeasure(long **idPerson**, Measure **m**):

Save a new measure on a health profile of a person. Takes as input the id of a person and a [Measure](#measure) object. Save the measure and then return the saved object.

*Input parameters:*

- **idPerson**: the id of the person on which the measure is correlated.
- **measure**: the measure which will be saved.

***

- getMeasure(long **mid**):

This method return a [Measure](#measure) object filtered by ID.

*Input parameters:*

- **mid**: the id of the measure.

***

- getMeasureHistory(long **personId**):

This method returns a least of [Measure](#measure) which represent the whole measure history of a person.

*Input parameters*:
- **personId**: the ID of the person.

***

- updateMeasure(Measure **m**):

This method updates an already existing [Measure](#measure).

*Input parameters*:

- **m**: the measure to update

***

- deleteMeasure(long **personId**, long **mid**):

This method deletes a [Measure](#measure) from the database.

*Input parameters:*

- **personId**: the id of the person which owns the measure.
- **mid**: the id of the measure to delete.

***

- getMeasureTypes():

This method return all the measure type available (steps, weight, etc..).

***
- getWeatherForecast(long **personId**):

This method return the weather forecast for the area into the person live.

This method returns a [WeatherForecast](#weather_forecast "") object.

*Input parameters:*

- **personId**: the ID of the person.

## Objects description:

- <a name="person"></a> **Person**:

This object contains all the personal information of the person. It contains:

- the id of the person;
- the name of the person;
- the surname;
- the birthrate;
- the username;
- the password;
- the city into the person live;
- the country into the person live;
- the username of the telegram account of the person;
- the ID of the telegram account of the person
- A boolean value which specify if the telegram account of the person is visible.
- the [CurrentHealth](#current) object.

The *Person* object is defined by the following XML schema:
```xml
<xs:schema xmlns:tns="http://soap.dataservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" >

    <xs:element name="person" type="person_type"/>

    <xs:complexType name="person_type">
        <xs:sequence>
            <xs:element name="birthdate" type="xs:dateTime" minOccurs="0"/>
            <xs:element name="city" type="xs:string" minOccurs="0"/>
            <xs:element name="country" type="xs:string" minOccurs="0"/>
            <xs:element name="firstname" type="xs:string" minOccurs="0"/>
            <xs:element name="healthProfile" type="healthProfile_type" minOccurs="0"/>
            <xs:element name="idPerson" type="xs:long"/>
            <xs:element name="lastname" type="xs:string" minOccurs="0"/>
            <xs:element name="password" type="xs:string" minOccurs="0"/>
            <xs:element name="sex" type="xs:string" minOccurs="0"/>
            <xs:element name="telegramID" type="xs:string" minOccurs="0"/>
            <xs:element name="telegramUsername" type="xs:string" minOccurs="0"/>
            <xs:element name="username" type="xs:string" minOccurs="0"/>
            <xs:element name="usernameVisible" type="xs:boolean" minOccurs="0"/>
        </xs:sequence>
    </xs:complexType>

    <xs:complexType name="healthProfile_type">
        <xs:sequence>
            <xs:element name="currentHealth" type="currentHealth_type" minOccurs="0"/>
        </xs:sequence>
    </xs:complexType>

    <xs:complexType name="currentHealth_type">
        <xs:sequence>
            <xs:element name="measure" type="measure_type" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
        </xs:sequence>
    </xs:complexType>

    <xs:complexType name="measure_type">
        <xs:sequence>
            <xs:element name="dateRegistered" type="xs:dateTime" minOccurs="0"/>
            <xs:element name="measureType" type="xs:string" minOccurs="0"/>
            <xs:element name="measureValue" type="xs:double" minOccurs="0"/>
            <xs:element name="mid" type="xs:long"/>
        </xs:sequence>
    </xs:complexType>

</xs:schema>

```


***

- <a name="current"></a> **CurrentHealth**:

This object contains the current heath state of the person, in particular it contains the latest [Measure](#measure) of the person.

The *CurrentHealth* object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.dataservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0">

    <xs:element name="currentHealth" type="currentHealth_type"/>

    <xs:complexType name="currentHealth_type">
        <xs:sequence>
            <xs:element name="measure" type="measure_type" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
        </xs:sequence>
    </xs:complexType>

    <xs:complexType name="measure_type">
        <xs:sequence>
            <xs:element name="dateRegistered" type="xs:dateTime" minOccurs="0"/>
            <xs:element name="measureType" type="xs:string" minOccurs="0"/>
            <xs:element name="measureValue" type="xs:double" minOccurs="0"/>
            <xs:element name="mid" type="xs:long"/>
        </xs:sequence>
    </xs:complexType>

</xs:schema>

```

***
- <a name="measure"></a> **Measure**:

This object represent a measure, it contains:

- the name of the measure;
- the type of the measure (e.g. steps, height, etc..);
- the value of the measure. 

The *Measure* object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.dataservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0">

    <xs:element name="measure" type="measure_type"/>

    <xs:complexType name="measure_type">
        <xs:sequence>
            <xs:element name="dateRegistered" type="xs:dateTime" minOccurs="0"/>
            <xs:element name="measureType" type="xs:string" minOccurs="0"/>
            <xs:element name="measureValue" type="xs:double" minOccurs="0"/>
            <xs:element name="mid" type="xs:long"/>
        </xs:sequence>
    </xs:complexType>

</xs:schema>

```

***

- <a name="weather_forecast"></a> **WeatherForecast**

This object contain the weather condition of a specific area. It contains:

- location information;
- temperature information;
- humidity information;
- pressure information;
- wind information;
- clouds information;
- visibility information;
- precipitation information;
- weather information (sunny, cloudy, rainy, etc..)
- the date on which this information has been updated last time.


The *WeatherForecast* object is defined by the following XML schema:

```xml
<xsd:schema xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <xsd:element name="weatherForecast" type="current_type">

    </xsd:element>

    <xsd:complexType name="current_type">
        <xsd:sequence>
            <xsd:element name="city" type="city_type"/>
            <xsd:element name="temperature" type="temperature_type"/>
            <xsd:element name="humidity" type="umidity_type"/>
            <xsd:element name="pressure" type="pressure_type"/>
            <xsd:element name="wind" type="wind_type"/>
            <xsd:element name="clouds" type="clouds_type"/>
            <xsd:element name="visibility" type="visibility_type"/>
            <xsd:element name="precipitation" type="precipitation_type"/>
            <xsd:element name="weather" type="weather_type"/>
            <xsd:element name="lastupdate" type="lastupdate_type"/>
        </xsd:sequence>
    </xsd:complexType>

    <xsd:complexType name="city_type">
        <xsd:sequence>
            <xsd:element name="coord" type="coord_type"/>
            <xsd:element name="country" type="xsd:string"/>
            <xsd:element name="sun" type="sun_type"/>
        </xsd:sequence>
        <xsd:attribute name="id" type="xsd:long"/>
        <xsd:attribute name="name" type="xsd:string"/>
    </xsd:complexType>

    <xsd:complexType name="coord_type">
        <xsd:attribute name="lon" type="xsd:float"/>
        <xsd:attribute name="lat" type="xsd:float"/>
    </xsd:complexType>

    <xsd:complexType name="sun_type">
        <xsd:attribute name="rise" type="xsd:dateTime"/>
        <xsd:attribute name="set" type="xsd:dateTime"/>
    </xsd:complexType>

    <xsd:complexType name="temperature_type">
        <xsd:attribute name="value" type="xsd:float"/>
        <xsd:attribute name="min" type="xsd:float"/>
        <xsd:attribute name="max" type="xsd:float"/>
        <xsd:attribute name="unit" type="xsd:string"/>
    </xsd:complexType>

    <xsd:complexType name="umidity_type">
        <xsd:attribute name="value" type="xsd:float"/>
        <xsd:attribute name="unit" type="xsd:string"/>
    </xsd:complexType>

    <xsd:complexType name="pressure_type">
        <xsd:attribute name="value" type="xsd:float"/>
        <xsd:attribute name="unit" type="xsd:string"/>
    </xsd:complexType>

    <xsd:complexType name="clouds_type">
        <xsd:attribute name="value" type="xsd:float"/>
        <xsd:attribute name="name" type="xsd:string"/>
    </xsd:complexType>

    <xsd:complexType name="visibility_type">
        <xsd:attribute name="value" type="xsd:float"/>
    </xsd:complexType>

    <xsd:complexType name="precipitation_type">
        <xsd:attribute name="mode" type="xsd:string"/>
    </xsd:complexType>

    <xsd:complexType name="weather_type">
        <xsd:attribute name="number" type="xsd:float"/>
        <xsd:attribute name="value" type="xsd:string"/>
        <xsd:attribute name="icon" type="xsd:string"/>
    </xsd:complexType>

    <xsd:complexType name="lastupdate_type">
        <xsd:attribute name="value" type="xsd:dateTime"/>
    </xsd:complexType>

    <xsd:complexType name="wind_type">
        <xsd:sequence>
            <xsd:element name="speed" type="speed_type"/>
            <xsd:element name="gusts" type="xsd:string"/>
            <xsd:element name="direction" type="direction_type"/>
        </xsd:sequence>
    </xsd:complexType>

    <xsd:complexType name="speed_type">
        <xsd:attribute name="value" type="xsd:float"/>
        <xsd:attribute name="name" type="xsd:string"/>
    </xsd:complexType>

    <xsd:complexType name="direction_type">
        <xsd:attribute name="value" type="xsd:float"/>
        <xsd:attribute name="code" type="xsd:string"/>
        <xsd:attribute name="name" type="xsd:string"/>
    </xsd:complexType>
</xsd:schema>

```
