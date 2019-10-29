# Use case 6 realization: View All Rent History

## Rational

|Main flow|Question: what class ...|Answer|Justification|
|---------|------------------------|------|-------------|
|1. The company requests to see all the rent history.|... interacts with the user?|ViewAllRentHistoryUI|Pure Fabrication.|
||... coordinates the use case?|ViewAllRentHistoryController|Controller.|
||... knows the Rents?|RentManager|Information Expert: RentsManager knows all its Rents.|
||... has the RentsManager?|Company|High Coesion + Low Coupling: Company takes advantage of a RentList to manage its Rents.|
|2. The system shows the rent history of all clients.||||

## Systematization

From the rational results that the conceptual classes promoted to software classes are:

* Company
* Rent

Other identified software classes (e.g. Pure Fabrication):

* ViewAllRentHistoryUI
* ViewAllRentHistoryController
* RentManager

## Sequence diagram

![Sequence diagram](SD_UC6.png)

## Class diagram

![Class diagram](CD_UC6.png)
