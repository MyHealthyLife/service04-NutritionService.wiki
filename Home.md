# Nutrition Service

This service provides some useful tools to retrieve different foods to organize the meals of the user, in order to have a correct caloric intake. Every food has a type, so to organize every food set in the service and be able to retrieve easily certain type of foods. For instance, the service can be used from the upper layers to provide balanced daily meals by searching for foods that can provide more or less energy for the activities the user just made.
This service exposes a series of methods to read and update the sentences (and their types) through a *SOAP* interface.

Look at: [https://service04-nutritionservice.herokuapp.com/ws/nutrition?wsdl](https://service04-nutritionservice.herokuapp.com/ws/nutrition?wsdl) for the WSDL document.

## API documentation:
- readFoodList():

This method returns a FoodList object containing a list of all the foods present in the database.

***

- readFood(long foodId):

Given as input the identifier of the [Food](#food), it returns a Food object containing the data of that particular food present in the database.

*Input parameters*:
- **foodId**: the identifier of the food the user wants to retrieve.

***

- createFood(Food food):

This method creates a [Food](#food) object in the database with the data provided by the requester. It will eventually return the Food object just created.

*Input parameters*:
- **food**: The [Food](#food) object the remote user wants to store in the database

***

- updateFood(Food food):

Given as input a [Food](#food) object provided by the requester, tries to update the related food in the database. It will eventually return the same Food object (just updated)

*Input parameters*:
- **food**: The stored [Food](#food) object the remote user wants to update in the database

***

- deleteFood(long foodId):

This method deletes the [Food](#food) object in the database associated with that particular identifier. It will eventually return the identifier of the object just deleted.

*Input parameters*:
- **foodId**: The identifier of the Food object the remote user wants to delete from the database

***

- createFoodType(String typeName):

Given as input the string representation of the type of the food it creates a [FoodType](#foodtype) object in the database. This object will eventually be returned to the client.

*Input parameters*:
- **typeName**: A string representation of the name of the type the user wants to create

***

- deleteFoodType(long typeId):

Given as input the identifier of the [FoodType](#foodtype) object it will perform a deletion operation in the database to delete that particular type. It will eventually return the identifier of the object just deleted.

*Input parameters*:
- **typeId**: The identifier of the type the user wants to delete from the database

***

- updateFoodType(FoodType foodType):

Given as input a [FoodType](#foodtype) object provided by the requester, tries to update the related typein the database. It will eventually return the same FoodType object (just updated)

*Input parameters*:
- **foodType**: The stored [FoodType](#foodtype) object the remote user wants to update in the database

***

- readFoodTypeList():

It performs a simple query in the database to fetch all the available [FoodType](#foodtype) objects already inserted. The list of types will eventually be returned to the client.
It does not require any input parameter.

***

- setFoodType(long foodId, long typeId):

Given as input the identifier of the [Food](#food) object and the identifier of the [FoodType](#foodtype) object it sets the type to that particular sentence. The Food object that will be updated and eventually be returned to the client.

*Input parameters*:
- **foodId**: The identifier of the Food object the remote user wants to assign an existing type
- **typeId**: The identifier of the FoodType object the remote user wants to assign to an existing food

***

- findFoodByType(String typeName):

Given as input the string representation of the name of the [FoodType](#foodtype) object it performs a search in the database and retrieves all the [Food](#food) objects that have that particular type already setted.
It will eventually return a list of Food objects that match the search

*Input parameters*:
- **typeName**: The name of the type the user wants to use to filter the search of the Food objects

***

- findFoodByTypeFiltered(String typeName, Integer maxCal):

Given as input the string representation of the name of the [FoodType](#foodtype) object and the maximum calories it performs a search in the database and retrieves all the [Food](#food) objects that have that particular type already setted and are within the calories limit.
It will eventually return a list of Food objects that match the search

*Input parameters*:
- **typeName**: The name of the type the user wants to use to filter the search of the Food objects
- **maxCal**: The maximum number of calories a food has to have in order to match the search

***

- findFoodByTypeFilteredByCalories(Integer maxCal):

Given as input the maximum calories a food should have, it performs a search in the database and retrieves all the [Food](#food) objects that are within the calories limit.
It will eventually return a list of Food objects that match the search

*Input parameters*:
- **maxCal**: The maximum number of calories a food has to have in order to match the search

***

## Object description:

- <a name="food"></a>**Food**:

This object represent a single food and contains:

- the id (identifier) of the food;
- the name of the food;
- the calories related to that sentence;
- the [FoodType](#foodtype) reference for the type related to the food;

The *Food* object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.nutritionservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0">

  <xs:element name="food" type="food"/>

  <xs:complexType name="foodType">
    <xs:sequence>
      <xs:element name="idFoodType" type="xs:long" minOccurs="0"/>
      <xs:element name="category" type="xs:string" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>

  <xs:complexType name="food">
    <xs:sequence>
      <xs:element name="idFood" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="calories" type="xs:int" minOccurs="0"/>
      <xs:element name="foodType" type="foodType" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```

***

- <a name="foodtype"></a>**FoodType**:

This object represents the type related to a food and contains:

- the id (identifier) of the type;
- the category of the type;

This object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.nutritionservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0">

  <xs:element name="foodType" type="foodType"/>

  <xs:complexType name="foodType">
    <xs:sequence>
      <xs:element name="idFoodType" type="xs:long" minOccurs="0"/>
      <xs:element name="category" type="xs:string" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```
