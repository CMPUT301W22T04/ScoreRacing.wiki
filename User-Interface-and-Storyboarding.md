# **ScoreRacing Storyboard**

Note: The requirement numbers listed below refer to the corresponding numbers in the product backlog project, rather than the requirements listed in the project description. 

## Launch Screen (First time only)
 <img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/s1.PNG" height="580" width="320" >

- **Description:**
Create account for first time users or add (transfer) account for existing users. If the app has been opened before on this device, the app will instead open the Main Screen on startup.

- **Requirements:** 14, 16


- **Actions:**
[Create Account](#Account-Creation-Screen), 
[Add Account](#launch-camera-to-scan-qr-code-only-accept-login-qrcode)



## Account Creation Screen 
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/s2.PNG" height="580" width="320" >

- **Description:**
Generate a login QRcode for user and allow users to decide their account username.

- **Requirements:** 13, 14

- **Actions:**
[Confirm](#main-screen), 
[Cancel](#launch-screen-first-time-only)

## Launch Camera to Scan QR Code (Only accept Login QRCode) 
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/s3.PNG" height="580" width="320" >


- **Description:**
scan the login QRcode to login to an account.

- **Requirements:** 14, 16

- **Actions:**
[Scan login QRCode](#fragment---scanned-login-qrcode)


## Main Screen
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/s4.PNG" height="580" width="320" >

- **Description:**
Show player's username, profile picture, score and scanned QRCodes. Access to scanner and map

- **Requirements:**  2, 3, 10, 16

- **Actions:**
  * [Tap Profile](#profile-page-screen)
  * [Tap Camera Icon](#scanner)
  * [Tap Map Icon](#map)
  * [Tap Scoreboard Icon](#scoreboard)
  * [Tap Scanned QRCode](#qrcodepage)



## Profile Page Screen 
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/s5.PNG" height="580">


- **Description:**
Show all the details of an user's profile and allow user check their scanned codes(jump to Mainscreen).

- **Requirements:** 4, 5, 6, 7, 11, 15, 28

- **Actions:**
[Back](#main-screen),
[View Scanned Codes](#fragment---view-scanned-qrcode-list)


## Scanner
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/s6.PNG" height="580" width="320" >


- **Description:** 
Scan QRCodes. 
If it's a profile QRCode, launch the profile page.
If it's a new QRCode, launch QRCode Page Creation Screen.
If it's a normal QRCode with existing page, show the score and prompt the user to go to page.
If it's a login QRCode, prompt the user to login.


- **Requirements:** 8, 13, 14, 16

- **Actions:**
    * [Scan Profile QRCode](#profile-page-screen)
    * [Scan new normal QRCode](#create-qr-page-screen)
    * [Scan already scanned normal QRCode](#fragment---show-qrcode-score)
    * [Scan Login QRCode](#fragment---scanned-login-qrcode)

## Map
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/s7.PNG" height="580" width="320" >


- **Description:**
Show the map with user's location and nearby QR codes. The user can also search for (seek out) nearby QR codes by interacting with the map (e.g by panning or zooming).

- **Requirements:** 18, 19

- **Actions:**
[Back](#main-screen)

## Scoreboard
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/s8.PNG" width="680">

- **Description:**
Show game-wide high scores of all players. Show the player's rank in highest scoring, total number and sum of scores of QR codes scanned. Show the player's highest and lowest scoring QRCodes. Search for other players by user name.

- **Requirements:** 4, 11, 17, 20, 21, 22, 23

- **Actions:**
[Back](#main-screen), 
[View user Profile](#profile-page-screen)

## QRCodePage
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/s9.PNG" width="600">

- **Description:**
A page that represent the entry of scanned QRCode. The user can view informations associating to this QRCode, such as its location, score, comments, images, and the usernames of player that have scanned this QRCode. The user can also add images and comments to this page. When the user taps on the Map Icon, a map view showing a location of this QRCode is launched.

- **Requirements:** 11, 12, 27

- **Actions:**
[Back](#main-screen), 
[Map](#map)


## Create QR Page Screen
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/s10.png" width="520">


- **Description:**
When a new QRCode is scanned, the first person that scanned it has the right to name the page for this QRCode(required). They can also add location, image, and comment to the page(optional). If they do not wish to create the page, they can pressed exit and let the next player to scan this QRCode be the creator.

- **Requirements:** 1, 8, 9, 24, 25, 26

- **Actions:**
    * [Add](#create-qr-page-screen) - add Lat, Lon position to QR Page
    * [Remove](#create-qr-page-screen) - remove position from this page
    * [Gallery](#launch-gallery-to-select-picture)
    * [Camera](#launch-camera-to-take-picture)
    * [Create](#qrcodepage)
    * [Exit](#main-screen)

## Launch Camera to take picture 
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/s11.png" width="320">


- **Description:**
Lauch the camera so that user can take the picture of the object associates to the QRCode

- **Requirements:** 8

- **Actions:**
[Take a Picture](#create-qr-page-screen)


## Launch Gallery to Select Picture 
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/s12.png" width="320">

- **Description:**
Launch the image gallery for user to select the image that they want to upload for the QRCode page

- **Requirements:** 8

- **Actions:**
[Select a Picture](#create-qr-page-screen)

## Fragment - Scanned QRCode list action prompt
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/f1.PNG">

- **Description:**
When the user tapped on the scanned QRCode in the list, they can choose to view the page of that QRCode, or remove that QRCode from their scanned list

- **Requirements:** 3, 10

- **Actions:**
[Select](#qrcodepage), 
[Remove](#main-screen)


## Fragment - Scanned Login QRCode
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/f2.PNG">

- **Description:**
Prompt the user whether or not they want to switch the account when scanned the login QRCode

- **Requirements:** 14

- **Actions:**
[Yes](#main-screen), 
[No](#main-screen)

## Fragment - Show QRCode Score
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/f3.PNG">

- **Description:**
Launch a fragment to show the score of the QRCode,
and give the user the option to view the page for this QRCode or go back to main screen

- **Requirements:** n/a (intermediate step)

- **Actions:**
[View Page](#qrcodepage), 
[Dismiss](#main-screen)


## Fragment - View Scanned QRCode List
<img src="https://github.com/CMPUT301W22T04/ScoreRacing/blob/main/doc/wiki/f4.PNG">

- **Description:**
This fragment allows the user to view the scanned codes of a given profile (themselves or someone else). Clicking on a code’s entry will take the user to that QRCodePage.

- **Requirements:** 11

- **Actions:**
[View QR Code Page](#qrcodepage)

