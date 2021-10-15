_NB! Notation info: ... in the extension test cases means that the steps up to this point are same as in the main success scenario test case._
# **Test Case #1**  
**Use Case being tested:**    
[Use Case #5](https://github.com/TanelOrumaa/Estonian-ID-card-mobile-authenticator-POC/wiki/Use-Cases#use-case-5)  : Displaying the public information of the ID card in the authentication application  
**Inputs:**  
A valid Estonian ID card with a NFC interface  
The CAN (Card Authentication Number) of the ID card  
**Initial system state:**  
The application’s home screen is opened.  
The NFC connection is enabled on the smartphone and the system has permission to use it.  
___
**Main success scenario test:**  
1. The user starts the process to read information from the ID card.  
2. The user enters the valid CAN.  
3. The user puts the ID card against the smartphone.  
4. The user clicks to see the results.

**Expected results:**  
&nbsp;&nbsp;&nbsp;&nbsp;Personal information is retrieved from the ID card.  
&nbsp;&nbsp;&nbsp;&nbsp;The system notifies the user that the data has been retrieved from the ID card.  
&nbsp;&nbsp;&nbsp;&nbsp;The full name and the personal identification number of the card’s owner is displayed.  
___
**Extension test: ID card not detected**  
&nbsp;&nbsp;&nbsp;&nbsp;2. ...  
&nbsp;&nbsp;&nbsp;&nbsp;3. The user does not put the ID card against the phone during the next 90 seconds.  

**Expected results:**  
&nbsp;&nbsp;&nbsp;&nbsp;The system was not able to establish connection with an ID card.   
&nbsp;&nbsp;&nbsp;&nbsp;The system notifies that ID card was not detected.  
&nbsp;&nbsp;&nbsp;&nbsp;The user is back on the home screen of the application.  
___
**Extension test: Invalid CAN entered**
1. ...  
2. The user enters an invalid CAN (for example 000000).  
3. The user puts the ID card against the smartphone.  

**Expected results:**  
&nbsp;&nbsp;&nbsp;&nbsp;The system is unable to retrieve information from the ID card.  
&nbsp;&nbsp;&nbsp;&nbsp;The system notifies the user that the CAN was invalid.  
&nbsp;&nbsp;&nbsp;&nbsp;The user is returned to the application’s home screen.  
___
_Currently not working! More details in release notes._  
**Extension test: ID card removed from the smartphone before allowed**  
&nbsp;&nbsp;&nbsp;&nbsp;2. ...  
&nbsp;&nbsp;&nbsp;&nbsp;3. The user puts the ID card against the smartphone and removes it immediately.  

**Expected results:**  
&nbsp;&nbsp;&nbsp;&nbsp;The connection between the ID card and smart card was lost.  
&nbsp;&nbsp;&nbsp;&nbsp;The system notifies the user that connection to the ID card was lost.  
&nbsp;&nbsp;&nbsp;&nbsp;The user is returned to the application’s home screen.

# **Test Case #2**  
**Use Case being tested:**    
[Use Case #4](https://github.com/TanelOrumaa/Estonian-ID-card-mobile-authenticator-POC/wiki/Use-Cases#use-case-4)  : Saving the CAN of the ID card on the phone  
**Inputs:**  
The CAN (Card Authentication Number) of an ID card  
**Initial system state:**  
The application’s home screen is opened.  
___
**Main success scenario test:**  
1. The user opens the app's settings and chooses to save the CAN of the ID card.  
2. The user enters the valid CAN.  

**Expected results:**  
&nbsp;&nbsp;&nbsp;&nbsp;The system notifies the user that the CAN has been saved.  
&nbsp;&nbsp;&nbsp;&nbsp;The CAN is saved and displayed to the user.  
___
**Extension test: Invalid CAN entered**
1. ...  
2. The user enters an invalid CAN (for example 000000).  

**Expected results:**  
&nbsp;&nbsp;&nbsp;&nbsp;The system notifies the user that the CAN was invalid.  
&nbsp;&nbsp;&nbsp;&nbsp;The user is returned to the application’s home screen.  

# **Test Case #3**  
**Use Case being tested:**    
[Use Case #6](https://github.com/TanelOrumaa/Estonian-ID-card-mobile-authenticator-POC/wiki/Use-Cases#use-case-6)  : Using biometric authentication to enter PIN 1 during the authentication process  
**Inputs:**  
A fine finger  
**Initial system state:**  
The user has enabled biometric authentication in the application’s settings.  
The user has saved a valid PIN 1 to the biometric authentication method.  
The application has launched to authenticate the user and the user is shown a biometric authentication dialog.  
___
**Main success scenario test:**  
1. The user touches a fingerprint sensor on the device.  

**Expected results:**  
&nbsp;&nbsp;&nbsp;&nbsp;The fingerprint is detected and the application enters PIN 1 for the user automatically.  
___
**Extension test: Device's biometric authentication functionality is inaccessible**   

**Expected results:**  
&nbsp;&nbsp;&nbsp;&nbsp;The system notifies the user that biometric authentication is currently unavailable.  
&nbsp;&nbsp;&nbsp;&nbsp;The user is asked to enter PIN 1 manually.  
___
**Extension test: Invalid fingerprint**
1. ...  

**Expected results:**  
&nbsp;&nbsp;&nbsp;&nbsp;The system notifies the user that biometric authentication has failed due to a non-matching fingerprint.  
&nbsp;&nbsp;&nbsp;&nbsp;The user is asked to enter PIN 1 manually.  
___
**Extension test: Invalid PIN 1**  
**Initial system state:**  
The user has saved an invalid PIN 1 to the biometric authentication method.  

1. ...

**Expected results:**  
&nbsp;&nbsp;&nbsp;&nbsp;The system notifies the user that biometric authentication has failed, because the saved PIN 1 is invalid.  
&nbsp;&nbsp;&nbsp;&nbsp;The authentication process is cancelled.  
&nbsp;&nbsp;&nbsp;&nbsp;Biometric authentication mode is automatically turned off by the application in the settings until a new PIN 1 is saved to this feature in order to avoid future use of this feature with an invalid PIN 1.  
