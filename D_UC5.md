# Use Case 5: View rental history

## Rational

| Main flow                                                    | Question: what class ...                   | Answer                      | Justification                                                |
| ------------------------------------------------------------ | ------------------------------------------ | --------------------------- | ------------------------------------------------------------ |
| 1. The renter requests to view the rental history.           | ...interacts with the user?                | ViewRentalHistoryUI         | Pure Fabrication                                             |
|                                                              | ...coordinates the use case?               | ViewRentalHistoryController | Controller                                                   |
| 2. The system shows a list of simplified rental information (_i.e.,_ the identification of the rented car and the time period). | ...knows which user is logged in?          | CurrentSession              |                                                              |
|                                                              | ...knows the rentals of the company?       | RentalManager               | Information Expert: the rental manager contains all the rentals. |
|                                                              | ...knows which rental belongs to the user? | Rental                      | Information Expert: the rental has a reference to the renter (user). |

**The following flow is optional. It occurs when the renter intends to view a detailed rental information.**

| Main flow                                                    | Question: what class ...                | Answer | Justification                                                |
| ------------------------------------------------------------ | --------------------------------------- | ------ | ------------------------------------------------------------ |
| 3. The renter selects a rental from the list.                |                                         |        |                                                              |
| 4. The system shows the detailed information of the selected rental. | ...knows the information of the rental? | Rental | Information Expert: the rental class is responsible for knowing its own data. |

## Systematization

From the rational results that the conceptual classes promoted to software classes are:

* Company
* Rental
* User

Other identified software classes (e.g. Pure Fabrication):

* ViewRentalHistoryUI
* ViewRentalHistoryController
* CurrentSession
* RentalManager

## Sequence diagram

![Sequence Diagram](SD_UC5.png)

## Class diagram

![Class Diagram](CD_UC5.png)