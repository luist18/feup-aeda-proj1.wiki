# Use case 1: Manage Provided Vehicles

## Rational

|Main flow|Question: what class ...|Answer|Justification|
|---------|------------------------|------|-------------|
|1. The provider requests the management of the vehicles.|... interacts with the user?|ManageProvidedVehiclesUI|Pure Fabrication.|
||... coordinates the use case?|ManageProvidedVehiclesController|Controller.|
|2. The system asks what the provider wishes to do.||||

**From now on three paths can be taken, each one of them is described below.**

### Addition of a vehicle 

|Main flow|Question: what class ...|Answer|Justification|
|---------|------------------------|------|-------------|
|3. The provider chooses to add a vehicle to their personal list.|... interacts with the user?|AddVehicleUI|Pure Fabrication.|
||... coordinates the operation?|AddVehicleController|Controller.|
|4. The system asks for the type of vehicle.||||
|5. The provider chooses the type of vehicle.||||
|6. The system asks the vehicle specifications.||||
|7. The provider inserts the vehicle specifications.||||
|8. The system shows the vehicle information and requests confirmation.|... creates the Vehicle?|VehiclesList|Creator: VehiclesList aggregates Vehicles.|
||... knows the VehiclesList?|Provider|High Coesion + Low Coupling.|
||... knows the current Provider?|CurrentSession||
|9. The provider confirms.||||
|10. The system add the vehicles to the provider's personal list.|... validates the Vehicle?|VehiclesList|Information Expert: VehiclesList knows all the Vehicles.|

### Removal of a vehicle

|Main flow|Question: what class ...|Answer|Justification|
|---------|------------------------|------|-------------|

### Edition of vehicle preferences

|Main flow|Question: what class ...|Answer|Justification|
|---------|------------------------|------|-------------|

## Systematization

From the rational results that the conceptual classes promoted to software classes are:


Other identified software classes (e.g. Pure Fabrication):


## Sequece diagram

![Sequence diagram](SD_UC1.png)

* **Addition of a vehicle**

![Sequence diagram](SD_UC1.1.png) 

* **Removal of a vehicle**

![Sequence diagram](SD_UC1.2.png) 

* **Edition of vehicle preferences**

![Sequence diagram](SD_UC1.2.png) 

## Class diagram

![Class diagram](CD_UC1.png)
