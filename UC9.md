# UC9 Realization - Register

## Rational

| **Main flow**                                                | **Question: What class ...**           | **Answer**               | **Justification**                                            |
| ------------------------------------------------------------ | -------------------------------------- | ------------------------ | ------------------------------------------------------------ |
| 1. The unregistered user starts the registration.            | ... interacts with the user?           | RegisterClientUI         | PureFabrication                                              |
|                                                              | ... coordinates the UC?                | RegisterClientController | Controller                                                   |
| 2. The system requests the user information (i.e. name, contact, address). |                                        |                          |                                                              |
| 3. The unregistered user inserts the requested information.  |                                        |                          |                                                              |
| 4. The system verifies the information.                      | ... verifies the information locally?  | Client                   | Information Expert: the information belongs to the client    |
|                                                              | ... verifies the information globally? | ClientsManager           | Information Expert: the clients manager contains all the clients |
|                                                              | ... knows the ClientsManager?          | Company                  | High Cohesion + Low Coupling                                 |
|                                                              | ... creates the Client?                | ClientsManager           | Creator: the clients manager aggregates clients              |
| 5. The system shows the information, requesting confirmation. |                                        |                          |                                                              |
| 6. The unregistered user confirms.                           | ... saves the client information?      | ClientsManager           | Information Expert                                           |



## Sequence Diagram

![UC9 Sequence Diagram](UC9_SSD.png)

![UC9 Class Diagram](UC9_CD.png)