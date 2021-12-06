| Test Case ID | Related requirements | Initial system state / input (data, action) | Expected system state/outputs | Actual Result | Fix? | Result after fix |
|---|---|---|---|---|---|---|
|TC #1|UC #5|**Success scenario test:** User with a valid Estonian ID card and saved CAN reads the ID card with the application.|The personal information from the ID card is displayed.|Expected result|No|Fixing not needed|
|---|---|**Extension test:** User with a valid Estonian ID card uses the wrong CAN to read the ID card info.|The user is notified that the CAN is wrong and the CAN is deleted from the application.|Expected result|No|Fixing not needed|
|---|---|**Extension test:** User with a valid Estonian ID cards removes it immediately when the card has been detected.|The user is notified that the ID card was removed too quickly.|Exected result|No|Fixing not needed|
|TC #2|UC #4|**Success scenario test:** The user saves the CAN of the ID card on the application.|The application notifies the user that the CAN has been saved and it is displayed to the user.|Expected result|No|Fixing not needed|
|TC #4|UC #7|**Success scenario test:** The user launches the application from the website. The user enters the CAN and PIN 1 of the card and puts the ID card against the smartphone.|The application closes itself at the end automatically|Expected result|No|Fixing not needed|
|TC #5|UC #8|---|---|---|---|---|
|TC #7|UC #10|---|---|---|---|---|
|TC #9|UC #12|---|---|---|---|---|