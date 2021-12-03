# Peer Review Response (not finished)

### Code Review
The unused code has been removed from the project. We changed the library for making HTTP POST requests at the last minute before the iteration 3 deadline, but we forgot to delete the classes that we had used with the previous library.

### Acceptance tests
* **UC3: PIN 2 view**  
The PIN 2 view exists in the project, but this was unused as the signing feature had not yet been implemented.
* **UC6: biometric authentication**  
This feature will not be implemented. It was a low priority feature that we hoped to implement when we started with this project, but it was not possible. It may be implemented after the course has ended.
* **UC7: application closes automatically**  
This feature was implemented and tested at the time of the peer review. We are not sure why it didn't work for the peer review team.
* **UC8: authenticating to a website**  
The user is not asked for PIN 1 if it saved because the application prioritizes the speed of the authentication process. Otherwise the saving feature would become pointless. The user is not required to save PIN 1 in order to use the application so it is always possible to enter it manually.
* **UC10: authenticating to an application**  
Similarily to the UC7 there seems to be somekind of a misunderstanding here because the test mobile app is included in the project in the TestMobileApp folder and at the time of peer review it was possible to use it for authentication.
* **USN8: google talkback support**  
This feature did not work and it will not be implemented in order to focus on the more important task at the moment.

Additional: The bug that caused the application to crash while opening the settings menu from the settings menu has been fixed.

 