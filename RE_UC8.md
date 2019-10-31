# Use Case 8: Register



### Description

Registering is a common operation. In order to be a client or a client company, it is necessary to be registered. While registering some information are asked, those are later used to provide the user their most suitable offers and make a rent contract.



### Actors

#### Primary actor

* Unregistered User

#### Stakeholders

* Company



### Pre-conditions

The actor must be an unregistered user.



### Success guarantees

The unregistered user becomes an user.



### Steps

1. The unregistered user intends to become an user.
2. The systems asks the type of user (Client or Client Company).
3. The unregistered user inserts the type.
4. The systems asks their personal information (First and last name, the tax identification number and the address).
5. The unregistered user inserts their personal information.
6. The system asks their vehicle preferences (vehicle type, number of seats, cargo capacity, max weight).
7. The unregistered user inserts the vehicle preferences.
8. The system registers the user, generates a random password and sends it to the user.



### Variations

The unregistered user wishes to cancel the use case.

> The use case is aborted.

5. Fields are empty or invalid.

   > The unregistered used is warned. The use case goes to step 4 allowing the user to correct the invalid fields.
   
6. Fields are empty or invalid.

   > The unregistered user is warned. The use case goes to step 6 allowing the user to correct the invalid fields.



### Issues

* Is there any additional data necessary?

