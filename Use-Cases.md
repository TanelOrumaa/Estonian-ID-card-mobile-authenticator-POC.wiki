_NB! Use cases #1, #2 and #3 are only used in the include relationships with other use cases. These three use cases are not independent, but are duplicated in most of the other use cases so extracting them was necessary to avoid repetition, keep the use cases as concise as possible and improve readability._

# **Use Case #1**  
**Use Case Title:**  
Enter CAN (Card Authentication Number) of the ID card  
**Preconditions:**  
The authentication application is running on the phone.  
The UI layout that asks the user for CAN is active.  
**Primary actor:**  
User  
**Main success scenario:**  
1. The application asks the user to insert a valid CAN.
2. The user enters CAN into the provided input field.
3. The system checks if the length of the entered CAN is 6. 
4. The CAN is automatically saved.

**Extensions:**  
No extensions

**Related tasks:**  
[MOB-37](https://tvp-mobile-authentication.atlassian.net/browse/MOB-37), [MOB-39](https://tvp-mobile-authentication.atlassian.net/browse/MOB-39), [MOB-40](https://tvp-mobile-authentication.atlassian.net/browse/MOB-40)

**Related mockups:**
* [Asking for PIN 1](https://i.imgur.com/Z5DIeiO.png)
* [Asking for PIN 2](https://i.imgur.com/tXmu1P0.png)
* [When CAN hasn't been entered yet](https://i.imgur.com/5KgWrki.png)
* [View for adding CAN](https://imgur.com/MHyr2Br)
* [When added CAN is invalid](https://imgur.com/kRBBhv8)
* [The default view](https://i.imgur.com/wC2yOsk.png)
* [View for displaying public info](https://i.imgur.com/WqX4pmH.png)


# **Use Case #2**  
**Use Case Title:**  
Enter PIN1 of the ID card  
**Preconditions:**  
The authentication application is running on the phone.  
The UI layout that asks the user for PIN1 input is active.  
**Primary actor:**  
User  
**Main success scenario:**  
1. The application asks the user to insert a valid PIN1.
2. The user enters PIN1 into the allocated input field and then clicks on the “continue” button.
3. The system checks the length of the entered PIN1 to make sure that its length is an integer in the range [4, 12].  

**Extensions:**  
&emsp;3. The length of the PIN1 that the user entered in the input field is not an integer in the range [4, 12].  
&emsp;&emsp;a. The system cancels the action triggered by the "continue" button so that the user can change the entered PIN1.  

**Related tasks:**  
[MOB-37](https://tvp-mobile-authentication.atlassian.net/browse/MOB-37), [MOB-40](https://tvp-mobile-authentication.atlassian.net/browse/MOB-40)

**Related mockups:**
* [Asking for PIN 1](https://i.imgur.com/Z5DIeiO.png)
* [Asking for PIN 2](https://i.imgur.com/tXmu1P0.png)
* [The default view](https://i.imgur.com/wC2yOsk.png)
* [View for displaying public info](https://i.imgur.com/WqX4pmH.png)


# **Use Case #3**  
**Use Case Title:**  
Enter PIN2 of the ID card  
**Preconditions:**  
The authentication application is running on the phone.  
The UI layout that asks the user for PIN2 input is active.  
**Primary actor:**  
User  
**Main success scenario:**  
1. The application asks the user to insert a valid PIN2.  
2. The user enters PIN2 into the allocated input field and then clicks on the “next” button.  
3. The system checks the length of the entered PIN2 to make sure that its length is an integer in the range [5, 12].  

**Extensions:**  
&emsp;3. The length of the PIN2 that the user entered in the input field is not an integer in the range [5, 12].  
&emsp;&emsp;a. The system cancels the action triggered by the next button so the user can change the entered PIN2.  

**Related tasks:**  
[MOB-18](https://tvp-mobile-authentication.atlassian.net/browse/MOB-18), [MOB-37](https://tvp-mobile-authentication.atlassian.net/browse/MOB-37)

**Related mockups:**
* [Asking for PIN 1](https://i.imgur.com/Z5DIeiO.png)
* [Asking for PIN 2](https://i.imgur.com/tXmu1P0.png)
* [The default view](https://i.imgur.com/wC2yOsk.png)
* [View for displaying public info](https://i.imgur.com/WqX4pmH.png)


# **Use Case #4**  
**Use Case Title:**  
Save CAN of the ID card on the phone  
**Preconditions:**  
The mobile authentication application is installed on the user’s smartphone.  
The application is allowed to store information on the user’s smartphone.
The CAN is not saved at the start.  
**Primary actor:**  
User  
**Main success scenario:**  
1. The user opens the settings menu from the home screen of the application.  
2. The user chooses the option to save the CAN of the ID card.  
3. The application asks the user to enter a CAN (includes Use Case #1).  
4. The application notifies the user that the CAN has been saved to the application and displays it to the user in the settings menu.  

**Extensions:**  
None  

**Related tasks:**  
[MOB-37](https://tvp-mobile-authentication.atlassian.net/browse/MOB-37), [MOB-38](https://tvp-mobile-authentication.atlassian.net/browse/MOB-38), [MOB-40](https://tvp-mobile-authentication.atlassian.net/browse/MOB-40), [MOB-52](https://tvp-mobile-authentication.atlassian.net/browse/MOB-52), [MOB-53](https://tvp-mobile-authentication.atlassian.net/browse/MOB-53)

**Related mockups:**
* [Asking for PIN 1](https://i.imgur.com/Z5DIeiO.png)
* [Asking for PIN 2](https://i.imgur.com/tXmu1P0.png)
* [When CAN hasn't been entered yet](https://i.imgur.com/5KgWrki.png)
* [View for adding CAN](https://imgur.com/MHyr2Br)
* [When added CAN is invalid](https://imgur.com/kRBBhv8)
* [The default view](https://i.imgur.com/wC2yOsk.png)
* [View for displaying public info](https://i.imgur.com/WqX4pmH.png)


# **Use Case #5**  
**Use Case Title:**  
Display the public information of the ID card in the authentication application  
**Preconditions:**  
The mobile authentication application is installed on the user’s smartphone.  
The smartphone has NFC capability and it is enabled and the user has given the application the permission to use the smartphone's NFC adapter.  
The user has a valid Estonian ID-card with NFC interface.  
**Primary actor:**  
User  
**Main success scenario:**  
1. The application asks the user to save the CAN of the ID card (includes Use Case #1) if it is not saved to the application.  
2. The application tells the user to touch the smartphone with the ID card. 
3. The user puts the ID card against the smartphone.  
4. The application notifies the user that the ID-card has been detected and establishes a PACE connection with the ID card using the CAN provided by the user previously in the step 1.  
5. The application retrieves from the card: first name, last name, national identification number, expiration date, citizenship and sex of the card owner.  
6. The application notifies the user that reading the information from the ID card is completed.  
7. The application displays the retrieved information to the user in a formatted way.  

**Extensions:**  
&emsp;3. The user fails to put the ID card against the smartphone.  
&emsp;&emsp;a. The system keeps waiting for the card as long as the application is active.  
&emsp;4a. The CAN provided by the user does not match the CAN on the ID card.  
&emsp;&emsp;a. The application fails to establish a secure connection with the ID card over the NFC connection.  
&emsp;&emsp;b. The application notifies the user that the CAN provided was not valid and returns the user to the home screen.  
&emsp;&emsp;c. The application deletes the saved CAN.  
&emsp;4b. The ID card is moved away from the smartphone NFC range before the information exchange between the smartphone and the ID card is completed.  
&emsp;&emsp;a. The application notifies the user that the connection to the ID card was lost and gives user the option to try again.  

**Related tasks:**  
[MOB-10](https://tvp-mobile-authentication.atlassian.net/browse/MOB-10), [MOB-16](https://tvp-mobile-authentication.atlassian.net/browse/MOB-16), [MOB-18](https://tvp-mobile-authentication.atlassian.net/browse/MOB-18), [MOB-37](https://tvp-mobile-authentication.atlassian.net/browse/MOB-37), [MOB-39](https://tvp-mobile-authentication.atlassian.net/browse/MOB-39), [MOB-40](https://tvp-mobile-authentication.atlassian.net/browse/MOB-40), [MOB-52](https://tvp-mobile-authentication.atlassian.net/browse/MOB-52), [MOB-53](https://tvp-mobile-authentication.atlassian.net/browse/MOB-53)

**Related mockups:**
* [Asking for PIN 1](https://i.imgur.com/Z5DIeiO.png)
* [Asking for PIN 1 when PIN is inserted](https://i.imgur.com/pfz4T8V.png)
* [Asking for PIN 2](https://i.imgur.com/tXmu1P0.png)
* [Asking for PIN 2 when PIN is inserted](https://i.imgur.com/89qUmjq.png)
* [When user inserts an invalid PIN](https://i.imgur.com/NDETrwz.png)
* [When CAN hasn't been entered yet](https://i.imgur.com/5KgWrki.png)
* [View for adding CAN](https://imgur.com/MHyr2Br)
* [When added CAN is invalid](https://imgur.com/kRBBhv8)
* [The default view](https://i.imgur.com/wC2yOsk.png)
* [View for displaying public info](https://i.imgur.com/WqX4pmH.png)
* [Error when NFC isn't active on the phone or when NFC rights aren't given for the app](https://i.imgur.com/nizDiXG.png)


# **~~Use Case #6~~**  
**~~Use Case Title:~~**  
~~Use biometric authentication to enter PIN1 during the authentication process~~  
~~_NB! Biometric authentication does not replace the need to use PIN1 for the authentication process, but it is a convenience feature that makes entering PIN1 faster as it is done automatically when fingerprint is used, thus saving the user a few seconds of time each time they use the application for authentication._~~  
**~~Preconditions:~~**  
~~The user’s phone has a fingerprint sensor.~~  
~~The user has given the application permissions to use this feature.~~  
~~The user has enabled biometric authentication in the application’s settings menu before the start of the authentication process.~~  
~~The user has saved a valid PIN1 to the biometric authentication method.~~  
**~~Primary actor:~~**  
~~User~~  
**~~Main success scenario:~~**  
~~1. The system displays a biometric authentication dialog that asks the user to touch a fingerprint sensor on the smartphone when PIN1 is needed during the authentication process.~~  
~~2. The user touches a fingerprint sensor on the smartphone.~~  
~~3. The system detects the fingerprint.~~  
~~4. The application enters PIN1 for the user automatically.~~  

**~~Extensions:~~**  
~~&emsp;1. The system is unable to access the smartphone's biometric authentication functionality.~~  
~~&emsp;&emsp;a. The application notifies the user that biometric authentication is currently unavailable.~~  
~~&emsp;&emsp;b. The application asks the user to enter PIN1 manually (includes Use Case #2).~~  
~~&emsp;3. The biometric authentication functionality does not accept the fingerprint provided by the user.~~  
~~&emsp;&emsp;a. The application notifies the user that biometric authentication has failed because the provided fingerprint does not match the expected fingerprint.~~  
~~&emsp;&emsp;b. The application asks the user to enter PIN1 manually (includes Use Case #2).~~  
~~&emsp;4. The PIN1 saved to the biometric authentication method is not valid.~~  
~~&emsp;&emsp;a. The system is not able to retrieve information from the ID card with an invalid PIN1.~~  
~~&emsp;&emsp;b. The application notifies the user that the PIN1 entered was not valid and cancels the authentication process.~~  
~~&emsp;&emsp;c. The application turns off biometric authentication mode until a new PIN1 is saved to this feature in the settings menu in order to avoid future use of this feature with an invalid PIN1.~~  

~~**Related tasks:**~~  
~~[MOB-28](https://tvp-mobile-authentication.atlassian.net/browse/MOB-28), [MOB-37](https://tvp-mobile-authentication.atlassian.net/browse/MOB-37), [MOB-38](https://tvp-mobile-authentication.atlassian.net/browse/MOB-38), [MOB-53](https://tvp-mobile-authentication.atlassian.net/browse/MOB-53)~~

~~**Related mockups:**~~
* ~~[When CAN hasn't been entered yet](https://i.imgur.com/5KgWrki.png)~~
* ~~[View for adding CAN](https://imgur.com/MHyr2Br)~~
* ~~[When added CAN is invalid](https://imgur.com/kRBBhv8)~~

# **Use Case #7**  
**Use Case Title:**  
Application automatically closes itself at the end of the authentication process  
**Preconditions:**  
The authentication application has been started by an intent coming from a different application or a website opened in the mobile browser on the same smartphone.  
The information has already been retrieved from the ID card.  
**Primary actor:**  
The authentication application  
**Main success scenario:**  
1. The system uses information retrieved from the ID card to create a JWT.  
2. The application sends the JWT to a mobile application or website that initially started the authentication application with an intent.  
3. The authentication application closes itself.  

**Extensions:**  
&emsp;3. The authentication application fails to close itself automatically.  
&emsp;&emsp;a. The user closes the application manually.  

**Related tasks:**  
[MOB-27](https://tvp-mobile-authentication.atlassian.net/browse/MOB-27), [MOB-53](https://tvp-mobile-authentication.atlassian.net/browse/MOB-53)

**Related mockups:**
* [After successful authentication workflow](https://i.imgur.com/OGEJyMl.png)
* [After successful signature workflow](https://i.imgur.com/m01nXdU.png)


# **Use Case #8**  
**Use Case Title:**  
Use the authentication application to log into a website  
**Preconditions:**  
The user has the authentication application installed on the mobile phone.  
NFC technology is enabled on the user’s smartphone and the user has given the authentication application the permission to use the NFC adapter.  
The user has a valid ID card with an NFC interface.  
A website that supports logging in with the authentication application is active in the device’s web browser.  
**Primary actor:**  
User  
**Main success scenario:**  
1. The user selects the authentication application option as a method for logging in.  
2. The website starts the authentication application with an intent.  
3. The application asks the user to enter the CAN of the ID card (includes Use Case #1) if it is not saved to the application.  
4. The application asks the user to enter the PIN1 of the ID card (includes Use Case #3) if it is not saved to the application. 
5. The application asks the user to put the ID card against the smartphone in the 90 second time window.  
6. The user puts the ID card against the smartphone.  
7. The application uses the provided CAN to establish a secure connection (PACE) with an ID card and PIN1 to retrieve protected information from the ID Card.  
8. The application uses information retrieved from the ID card to generate a JWT and delivers it to the website that started the authentication application in step 1.  

**Extensions:**  
&emsp;2. The authentication application is not found.  
&emsp;&emsp;a. The website informs the user that the login process failed as the application could not be found.  
&emsp;6. The user fails to put the ID card against the smartphone in the 90 second time window.  
&emsp;&emsp;a. The application cancels the authentication process.  
&emsp;&emsp;b. The application directs the user back to the website.  
&emsp;7a. The information exchange between the smartphone and ID card fails.  
&emsp;&emsp;a. The application cancels the authentication process and directs the user back to the website.  
&emsp;7b. The CAN provided by the user did not match the CAN of the ID card.  
&emsp;&emsp;a. The application fails to establish a secure connection with the ID card via the NFC.  
&emsp;&emsp;b. The application notifies the user that the provided CAN was incorrect.  
&emsp;&emsp;c. The application cancels the authentication process and directs the user back to the website along with a corresponding response.  
&emsp;7c. The PIN1 provided by the user is not valid.  
&emsp;&emsp;a. The application fails to retrieve information protected by PIN1 from the ID card.  
&emsp;&emsp;b. The application notifies the user that the provided PIN1 was not correct.  
&emsp;&emsp;c. The application cancels the authentication process and directs the user back to the website along with a corresponding response.  

**Related tasks:**  
[MOB-16](https://tvp-mobile-authentication.atlassian.net/browse/MOB-16), [MOB-18](https://tvp-mobile-authentication.atlassian.net/browse/MOB-18), [MOB-21](https://tvp-mobile-authentication.atlassian.net/browse/MOB-21), [MOB-23](https://tvp-mobile-authentication.atlassian.net/browse/MOB-23), [MOB-25](https://tvp-mobile-authentication.atlassian.net/browse/MOB-25), [MOB-37](https://tvp-mobile-authentication.atlassian.net/browse/MOB-37), [MOB-40](https://tvp-mobile-authentication.atlassian.net/browse/MOB-40), [MOB-42](https://tvp-mobile-authentication.atlassian.net/browse/MOB-42), [MOB-43](https://tvp-mobile-authentication.atlassian.net/browse/MOB-43), [MOB-44](https://tvp-mobile-authentication.atlassian.net/browse/MOB-44), [MOB-48](https://tvp-mobile-authentication.atlassian.net/browse/MOB-48), [MOB-52](https://tvp-mobile-authentication.atlassian.net/browse/MOB-52), [MOB-53](https://tvp-mobile-authentication.atlassian.net/browse/MOB-53)

**Related mockups:**
* [Asking for PIN 1](https://i.imgur.com/Z5DIeiO.png)
* [Asking for PIN 2](https://i.imgur.com/tXmu1P0.png)
* [The default view](https://i.imgur.com/wC2yOsk.png)
* [View for displaying public info](https://i.imgur.com/WqX4pmH.png)
* [Error when NFC isn't active on the phone or when NFC rights aren't given for the app](https://i.imgur.com/nizDiXG.png)


# **~~Use Case #9~~**  
**~~Use Case Title:~~**  
~~Use the authentication application to give a signature on a website~~  
~~**Preconditions:**~~  
~~The user is logged in to a website using the authentication application.~~  
~~The website supports the signature process of the authentication application.~~  
~~**Primary actor:**~~  
~~User~~  
~~**Main success scenario:**~~  
~~1. The user starts a process that requires a signature on a website.~~  
~~2. The website launches the authentication application with an intent.~~  
~~3. The application asks the user to enter a valid CAN of the ID card (includes Use Case #1) if it is not saved to the application.~~  
~~4. The application asks the user to enter a valid PIN2 (includes Use Case #2).~~  
~~5. The application asks the user to put the ID card against the smartphone in the 90 second time window.~~  
~~6. The user puts the ID card against the smartphone.~~  
~~7. The application uses the provided CAN to establish a secure connection with an ID card using NFC technology and then PIN2 to retrieve protected information from the card.~~  
~~8. The application uses the retrieved information to generate a JWT for signature and delivers it to the website that launched the application.~~  

~~**Extensions:**~~  
~~&emsp;2. The authentication application is not found.~~  
~~&emsp;&emsp;a. The website informs the user that the process of giving a signature has failed.~~  
~~&emsp;4. The user fails to put the ID card against the smartphone in the 90 second time window.~~  
~~&emsp;&emsp;a. The application cancels the authentication process.~~  
~~&emsp;&emsp;b. The application directs the user back to the website along with a corresponding response.~~  
~~&emsp;7a. The CAN provided by the user does not match the CAN of the ID card.~~  
~~&emsp;&emsp;a. The application fails to establish a secure connection with an ID card.~~  
~~&emsp;&emsp;b. The application cancels the process and returns the user to the website along with a corresponding response.~~  
~~&emsp;7b. The PIN2 provided by the user is not valid.~~  
~~&emsp;&emsp;a. The application fails to retrieve necessary information from the ID card.~~  
~~&emsp;&emsp;b. The application cancels the process and returns the user to the website along with a corresponding response.~~  
~~&emsp;7c. The NFC connection between the ID card and the smartphone is lost during the communication.~~  
~~&emsp;&emsp;a. The application fails to retrieve information from the ID card.~~  
~~&emsp;&emsp;b. The application cancels the process and returns the user to the website along with a corresponding response.~~  

~~**Related tasks:**~~  
~~[MOB-16](https://tvp-mobile-authentication.atlassian.net/browse/MOB-16), [MOB-18](https://tvp-mobile-authentication.atlassian.net/browse/MOB-18), [MOB-22](https://tvp-mobile-authentication.atlassian.net/browse/MOB-22), [MOB-23](https://tvp-mobile-authentication.atlassian.net/browse/MOB-23), [MOB-25](https://tvp-mobile-authentication.atlassian.net/browse/MOB-25), [MOB-37](https://tvp-mobile-authentication.atlassian.net/browse/MOB-37), [MOB-40](https://tvp-mobile-authentication.atlassian.net/browse/MOB-40), [MOB-42](https://tvp-mobile-authentication.atlassian.net/browse/MOB-42), [MOB-43](https://tvp-mobile-authentication.atlassian.net/browse/MOB-43), [MOB-44](https://tvp-mobile-authentication.atlassian.net/browse/MOB-44), [MOB-45](https://tvp-mobile-authentication.atlassian.net/browse/MOB-45), [MOB-50](https://tvp-mobile-authentication.atlassian.net/browse/MOB-50), [MOB-52](https://tvp-mobile-authentication.atlassian.net/browse/MOB-52), [MOB-53](https://tvp-mobile-authentication.atlassian.net/browse/MOB-53)~~

~~**Related mockups:**~~
* ~~[Asking for PIN 1](https://i.imgur.com/Z5DIeiO.png)~~
* ~~[Asking for PIN 2](https://i.imgur.com/tXmu1P0.png)~~
* ~~[The default view](https://i.imgur.com/wC2yOsk.png)~~
* ~~[View for displaying public info](https://i.imgur.com/WqX4pmH.png)~~
* ~~[Error when NFC isn't active on the phone or when NFC rights aren't given for the app](https://i.imgur.com/nizDiXG.png)~~


# **Use Case #10**  
**Use Case Title:**  
Use the authentication application to log into a mobile application running on the same device.  
**Preconditions:**  
The user has the authentication application installed on the smartphone.  
NFC is enabled on the user’s smartphone and the user has given the authentication application the permission to use it.  
The user has a valid ID card with an NFC interface.  
The target mobile application’s login process supports the authentication application.  
**Primary actor:**  
User  
**Main success scenario:**  
1. The user has the application that supports logging in with the authentication application open on the smartphone.  
2. The user selects the authentication application as a means for logging in.  
3. The mobile application starts the authentication application with an startActivityForResult intent.  
4. The authentication application asks the user to enter the CAN of the ID card (includes Use Case #1) if it is not saved to the application.  
5. The authentication application asks the user to enter the PIN1 of the ID card (includes Use Case #2) if it is not saved to the application.  
6. The authentication application asks the user to put the ID card against the smartphone in the 90 second time window.  
7. The user puts the ID card against the smartphone.  
8. The authentication application uses the provided CAN to establish a secure connection with an ID card and PIN1 to retrieve protected information from the ID Card.  
9. The authentication application uses the information retrieved from the ID card to generate a JWT and returns it to the initial application that started the startActivityForResult intent with an OK message.  

**Extensions:**  
&emsp;3. The authentication application is not found.  
&emsp;&emsp;a. The target application informs the user that the authentication process has failed.  
&emsp;7. The user fails to put the ID card against the smartphone in the 90 second time window.  
&emsp;&emsp;a. The authentication application cancels the authentication process.  
&emsp;&emsp;b. The application returns the user to the initial application along with a corresponding response.  
&emsp;8a. The connection between the smartphone and the ID card is lost.  
&emsp;&emsp;a. The authentication application cancels the authentication process and returns the user to the initial application along with a corresponding response.  
&emsp;8b. The CAN provided by the user does not match the CAN of the ID card.  
&emsp;&emsp;a. The authentication application fails to establish a secure connection with the ID card via the NFC.  
&emsp;&emsp;b. The application notifies the user that the CAN provided was incorrect.  
&emsp;&emsp;c. The application cancels the authentication process and returns the user back to the initial application along with a corresponding response.  
&emsp;8c. The PIN1 provided by the user is not valid.  
&emsp;&emsp;a. The authentication application fails to retrieve information protected by PIN1 from the ID card.  
&emsp;&emsp;b. The application notifies the user that the provided PIN1 was incorrect.  
&emsp;&emsp;c. The application cancels the authentication process and returns the user back to the initial application along with a corresponding response.  

**Related tasks:**  
[MOB-16](https://tvp-mobile-authentication.atlassian.net/browse/MOB-16), [MOB-18](https://tvp-mobile-authentication.atlassian.net/browse/MOB-18), [MOB-21](https://tvp-mobile-authentication.atlassian.net/browse/MOB-21), [MOB-23](https://tvp-mobile-authentication.atlassian.net/browse/MOB-23), [MOB-25](https://tvp-mobile-authentication.atlassian.net/browse/MOB-25), [MOB-37](https://tvp-mobile-authentication.atlassian.net/browse/MOB-37), [MOB-40](https://tvp-mobile-authentication.atlassian.net/browse/MOB-40), [MOB-41](https://tvp-mobile-authentication.atlassian.net/browse/MOB-41), [MOB-43](https://tvp-mobile-authentication.atlassian.net/browse/MOB-43), [MOB-44](https://tvp-mobile-authentication.atlassian.net/browse/MOB-44), [MOB-48](https://tvp-mobile-authentication.atlassian.net/browse/MOB-48), [MOB-52](https://tvp-mobile-authentication.atlassian.net/browse/MOB-52), [MOB-53](https://tvp-mobile-authentication.atlassian.net/browse/MOB-53)

**Related mockups:**
* [Asking for PIN 1](https://i.imgur.com/Z5DIeiO.png)
* [Asking for PIN 2](https://i.imgur.com/tXmu1P0.png)
* [The default view](https://i.imgur.com/wC2yOsk.png)
* [View for displaying public info](https://i.imgur.com/WqX4pmH.png)
* [Error when NFC isn't active on the phone or when NFC rights aren't given for the app](https://i.imgur.com/nizDiXG.png)


# **~~Use Case #11~~**  
~~**Use Case Title:**~~  
~~Use the authentication application to give a signature on a mobile application~~  
~~**Preconditions:**~~  
~~The mobile application supports the signature process of the authentication application.~~  
~~**Primary actor:**~~  
~~User~~  
~~**Main success scenario:**~~  
~~1. The user starts a process that requires a signature on the mobile application.~~  
~~2. The mobile application starts the authentication application with an startActivityForResult intent.~~  
~~3. The authentication application asks the user to enter a valid CAN of the ID card (includes Use Case #1) if it is not saved to the application.~~  
~~4. The authentication application asks the user to enter a valid PIN2 (includes Use Case #3).~~  
~~5. The authentication application asks the user to put the ID card against the smartphone in the 90 second time window.~~  
~~6. The user puts the ID card against the smartphone.~~  
~~7. The authentication application uses the provided CAN to establish a secure connection with an ID card using NFC technology and then PIN2 to retrieve protected information from the card.~~  
~~8. The application uses the information retrieved from the ID card to generate a JWT for signature and returns it along with an OK message to the application that started the startActivityForResult intent.~~  

~~**Extensions:**~~  
~~&emsp;2. The authentication application is not found.~~  
~~&emsp;&emsp;a. The initial application informs the user that the process of giving a signature has failed.~~  
~~&emsp;6. The user fails to put the ID card against the smart phone in the provided 90 second time window.~~  
~~&emsp;&emsp;a. The authentication application cancels the signature process.~~  
~~&emsp;&emsp;b. The application returns the user to the initial application along with a corresponding response.~~   
~~&emsp;7a. The CAN provided by the user does not match the CAN of the ID card.~~  
~~&emsp;&emsp;a. The system fails to establish a secure connection with the ID card via NFC.~~  
~~&emsp;&emsp;b. The authentication application notifies the user that the CAN provided was incorrect.~~  
~~&emsp;7b. The PIN2 provided by the user is not valid.~~  
~~&emsp;&emsp;a. The application fails to retrieve necessary information from the ID card.~~  
~~&emsp;&emsp;b. The application cancels the process and returns the user to the initial application along with a corresponding response.~~  
~~&emsp;7c. The NFC connection between the ID card and the smartphone is lost during the communication.~~  
~~&emsp;&emsp;a. The application fails to retrieve information from the ID card.~~  
~~&emsp;&emsp;b. The application cancels the process and returns the user to the initial application along with a corresponding response.~~  

~~**Related tasks:**~~  
~~[MOB-16](https://tvp-mobile-authentication.atlassian.net/browse/MOB-16), [MOB-18](https://tvp-mobile-authentication.atlassian.net/browse/MOB-18), [MOB-22](https://tvp-mobile-authentication.atlassian.net/browse/MOB-22), [MOB-23](https://tvp-mobile-authentication.atlassian.net/browse/MOB-23), [MOB-25](https://tvp-mobile-authentication.atlassian.net/browse/MOB-25), [MOB-37](https://tvp-mobile-authentication.atlassian.net/browse/MOB-37), [MOB-40](https://tvp-mobile-authentication.atlassian.net/browse/MOB-40), [MOB-41](https://tvp-mobile-authentication.atlassian.net/browse/MOB-41), [MOB-43](https://tvp-mobile-authentication.atlassian.net/browse/MOB-43), [MOB-44](https://tvp-mobile-authentication.atlassian.net/browse/MOB-44), [MOB-50](https://tvp-mobile-authentication.atlassian.net/browse/MOB-50), [MOB-52](https://tvp-mobile-authentication.atlassian.net/browse/MOB-52), [MOB-53](https://tvp-mobile-authentication.atlassian.net/browse/MOB-53)~~

~~**Related mockups:**~~
* ~~[Asking for PIN 1](https://i.imgur.com/Z5DIeiO.png)~~
* ~~[Asking for PIN 2](https://i.imgur.com/tXmu1P0.png)~~
* ~~[The default view](https://i.imgur.com/wC2yOsk.png)~~
* ~~[View for displaying public info](https://i.imgur.com/WqX4pmH.png)~~
* ~~[Error when NFC isn't active on the phone or when NFC rights aren't given for the app](https://i.imgur.com/nizDiXG.png)~~


# **Use Case #12 (new)**  
**Use Case Title:**  
Save PIN 1 of the ID card on the phone  
**Preconditions:**  
The mobile authentication application is installed on the user’s smartphone.  
The application is allowed to store information on the user’s smartphone.
The PIN 1 is not saved at the start.  
**Primary actor:**  
User  
**Main success scenario:**  
1. The user opens the settings menu from the home screen of the application.  
2. The user chooses the option to save the PIN 1 of the ID card.  
3. The application asks the user to enter a PIN 1 (includes Use Case #2).  
4. The application notifies the user that the PIN 1 has been saved to the application and displays it to the user in the settings menu.  

**Extensions:**  
None  

_The use case was previously missing as the user story for this functionality was missing as well._