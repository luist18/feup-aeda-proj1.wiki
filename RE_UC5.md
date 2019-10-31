# Use Case 5: View rental history



### Description

Viewing the rental history is an operation that can be performed by either the client or the client company, both referred as a **renter** from now on. When performing this use case, the renter is able to view a detailed description of their previous finished rentals.

Each single rental history holds a set of information, such as an identification of the vehicle rented, time period and the delivery date, a technical failure report (if any) and the cost.



### Actors

#### Primary actor

* Renter



#### Stakeholders

* Renter

* Company



### Pre-conditions

The renter must have at least one rented car.



### Success guarantees

A vehicle rental history is shown.



### Steps

1. The renter requests to view their rental history.

2. The system shows a list of simplified rental information (_i.e.,_ the identification of the rented car and the time period). 

   **Example:**

   1 - Audi A3 from 22/10 to 28/10
   2 - Renault Zoe from 31/10 to 3/11
   3 - Hyundai Kona on 22/11

   

   **The system allows the renter to select a vehicle from the list in order to view the detailed information.**

   3. The renter selects a rental from the list.

   2. The system shows the detailed information of the selected rental.

      **Example:**

      Rent no. 89314

      Vehicle information
      Brand: Audi
      Model: A3
      Fuel: Diesel
      Number plate: BD51 SMR

      Period information
      From: 22/10/2019 10:00
      To: 28/10/2019 20:00
      Delivery date: 28/10/2019 17:30

      Technical failure report
      N/A

      Cost information
      Per day: 220£
      Total cost: 1540£



### Variations

The provider wishes to cancel the use case.

> The use case is aborted.



### Issues

None.