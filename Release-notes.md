# Iteration 3 release notes

### What's New?

The settings menu was added to the application, which allows the user to save the CAN and the PIN 1 on the phone. If the CAN and PIN 1 are saved they are automatically entered. If the CAN does not match the CAN of the ID card the saved CAN is deleted.

The application now has english language support. The application displays estonian or english language according to the locale settings of the user's smartphone. The default language is english.

A test mobile app was created that can launch the MobileAuthApp with an intent. In the end the user is automatically returned to the MobileAuthApp.

A demo backend application based on Spring Boot and Kotlin was added to the project. The backend provides the nonce value with a GET request and can validate the token that it recieves with a POST request.

The user interface flow has been reworked so that it detectes whether the app was launched by the user itself or it has been launched by another application or a website.

### What's Changed?

The reader mode of the application now displays the document's expiration date, citizenship and sex of the user in addition to full name and national identity number.

The order of CAN and PIN fragments is changed in the application.

### Known Bugs?

When the application has been launched by the website it does not close entirely, but goes to the background, when user wants to cancel the auth process.

# Iteration 2 release notes

For guidance how to run the project look at [Readme](https://github.com/TanelOrumaa/Estonian-ID-card-mobile-authenticator-POC/edit/main/README.md)

APK for iteration 2 release can be downloaded from here: https://github.com/TanelOrumaa/Estonian-ID-card-mobile-authenticator-POC/actions/runs/1326585501

More info about installing third party applications on the Android phones: https://www.androidauthority.com/how-to-install-apks-31494/  

**NB! Before using the application make sure that the NFC is enabled on the phone, otherwise information can not be read from the ID card.**

### What's New?
* The GitHub Actions has been set up. Now .apk file is generated automatically whenever new code is pushed to the repository.
* The mobile authentication application can now read public information from the Estonian ID cards that have NFC interfance. This functionality is covered in more detail by [use case #5](https://github.com/TanelOrumaa/Estonian-ID-card-mobile-authenticator-POC/wiki/Use-Cases#use-case-5).

_NB! Currently the application does not throw a specific error message when the ID card is removed too fast (may throw incorrectly "wrong CAN" exception instead), but the 90 second timer and the wrong CAN error messages are shown to the user when the time runs out or CAN is wrong._

### What's Changed?
* The documentation of the project has been updated. All functional requirements are now covered by use cases and the existing two requirements from the iteration 1 have been changed to better represent the system under development.

### Additional guide about using the application
1. Make sure that NFC is enabled on the phone.
1. Open the application on the phone using one of the methods mentioned above.
1. To begin click "Alusta".
1. Enter the CAN (Card Authenticaton Number) of the ID card. It is under the photo on the ID card with a title "KASUTAJA ALLKIRI/HOLDER'S SIGNATURE".
1. Click "Edasi" to proceed.
1. Put the ID card against the smartphone.
1. Wait until the application says "Kaart on tuvastatud." and don't move the ID card until the application says "Andmed loetud".
1. Click "Edasi" to proceed.
1. The application now displays full name and the national identification number of the ID card holder.
1. Click "Unusta" to make the application forget the data and to go the beginning.


