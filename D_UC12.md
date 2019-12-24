# Use case 12: View Inactive Clients

## Rational

|Main flow|Question: what class ...|Answer|Justification|
|---------|------------------------|------|-------------|
|1. The renter requests to view the inactive clients.|... interacts with the user?|ViewInactiveClientsUI|Pure Fabrication.|
||... coordinates the use case?|ViewInactiveClientsController|Controller.|
|2. The system shows the list of inactive clients.|... knows the inactive clients?|||

## Systematization

From the rational results that the conceptual classes promoted to software classes are:

* Renter
* Preference

Other identified software classes (e.g. Pure Fabrication):

* ManagePreferencesUI
* ManagePreferencesController
* PreferenceList
* CurrentSession

## Sequece diagram

![Sequence diagram](SD_UC9.png)

## Class diagram

![Class diagram](CD_UC9.png)
