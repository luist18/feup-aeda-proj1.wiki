# Use Case 4: Manage rented vehicles



### Description

Managing a vehicle is an operation that can be performed by either the client or the client company, both referred as a **renter** from now on. The renter has a set of operations related to the vehicles that they are currently renting, such as report vehicle technical failure and deliver vehicle. 

On the one hand, when reporting a vehicle technical failure the company is warned with a brief report from the renter. On the other hand, the process of delivering a vehicle consists of scheduling a date to deliver the vehicle earlier than the predefined date - by default, the delivery date is the final date of the contract. The remaining hours will still be charged.



### Actors

#### Primary actor

* Renter

#### Stakeholders

* Renter

* Company



### Pre-conditions

The renter must be renting at least one vehicle.



### Success guarantees

A vehicle technical failure is reported or a vehicle is delivered.



### Steps

1. The renter requests the management of their rented vehicles.

2. The systems asks the renter to select the operation.

From now on two path can be taken, each one of them is described below.

##### Report technical failure

3. The renter intends to report a technical failure.
4. The systems asks to select an active rental.
5. The renter selects a rental.
6. The system asks for a description of the technical failure.
7. The renter describes the technical failure.
8. The system registers the technical failure.

##### Schedule vehicle delivery

3. The renter intends to schedule the vehicle delivery date.
4. The systems asks to select an active rental.
5. The renter selects a rental.
6. The system asks for a _suitable delivery date_.
7. The renter inserts a delivery date.
8. The system registers the delivery date.



_Suitable delivery date_, a date before the final date of the contract and within the working interval of the company.



### Variations

The renter wishes to cancel the use case.

> The use case is aborted.

##### Report technical failure

5. The description is empty.

   > The system asks for a new description (step 4).

##### Deliver vehicle

5. The delivery date is invalid.

   > The system asks for a new delivery date (step 4).



### Issues

None.