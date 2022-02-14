ScoreRacing CRC
>

|QR Code / Barcode [Scannable] |
| --------------- | ---------- |
|Store Content    |Scanner     |
|Gets scanned     |Camera      |
|Gets photo taken |Score       |
|Gets scored      |            |

| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |


|Scanner                                              |
|Scan code and send to Hasher(get content) |Scannable |
|                                          |Camera    |
|                                          |Hasher    |



|Camera                                              |
|Uses scanner to scan QR code          |Scanner      |
|Takes image of QR code location       |Image        |
Resize the image to not take up space |User/Player  |



|Image                                  |
|Produced by Camera        |User/Player |
|Optional creation by user |Location    |
|                          |Camera      |



|Score/Point                  |
|Calculated by Hasher |Hasher |



|Profile                                                     |
|Username and contact information                |Scoreboard |
|View Collected QRCode(open up QRCodePage)       |Rank       |
|View the rank of players                        |QRCodePage |
|View their own total scores and their own ranks |           |
|Has QR code representing itself                 |           |



|Player/User                                  |                |
|Have account                                 |Account         |
|Scan QRCode(Record the Hash) and take photos |QRcode          |
|Add comments to QRCodePage                   |Camera          |
|Add image to QRCodePage                      |Location        |
|Share the scanned code location and photo    |QRCodePage      |
|Remove QRCode from account                   |Comments        |
|                                             |Image           |
|                                             |QRCodeGenerator |



|Owner/Admin                                |
|Able to edit/delete QRCodePage |QRCodePage |
|Able to delete user’s Account  |Account    |
|                               |Profile    |



|Account                                                |
|Can login using personal QRCode               |QRCode  | 
|Contain username (owns profile)               |Profile |
|Manage profile(add/remove QRCode to the list) |        |



|QRCodeGenerator                    |
|Generates profile QR code |Account |
|Generates account QR code |Profile |



|Map                                       |
|See nearby QRCode with Location |Location |
|Search QRCode with geolocation  |QRcode   |



|Scoreboard                                    |
|Show user ranking with highscore |Score/Point |
|Show username                    |User/Player |
|Search username                  |Profile     |



|Rank                                       |
|Rank users with Scoreboard |Scoreboard     |
|                           |User/Player    |
|                           |RankCalculator |



|Location                                    |
|Stores and shares user’s location |Distance |
|                                  |Map      |        
|                                  |User     |




|Distance                                             |
|Represents user’s distance from QR codes |Location   |
|                                         |Map        |
|                                         |QRCodePage |



|Hasher                                            |
|Takes the content of the QRCode and do    |QRCode |
|some calculating/hashing scheme to                |
|generate score/ QRCodePage reference              |



|RankCalculator                         |
|Calculates rank for:       |Score      |
|  -Highest QR Code score   |Profile    |
|  -Total QR codes          |Rank       |
|  -Sum of QR codes         |Scoreboard |



|QRCodePage
|Displays information about scanned QR code          |Location(s)
|(location, Image, score, comments, username , etc…) |Score
|                                                    |Image(s)
|                                                    |Map
|                                                    |Comment(s)
|                                                    |Profile(s)



|Comment                                                                   |
|Can be added to QRCodePage by user (with associated profile) |QRCodePage  |
|Can be removed from QRCodePage by (with associated profile)  |Profile     |
|Can be removed from QRCodePage by admin                                   |



Database
 - User
    - Username (Key?)
    - Personal QRcode binded with game status
    - TotalScore
    - HighScore
    - NumberOfScanned
    - Scanned QRcode(recorded hashed QRCode Content)
    - Device ID
    - Another Personal QRcode binded with account log in
    - LocationPermission
 - QRCodePage
    - Hashed QRCode Content(Key)
    - Location
    - Score
    - Comments
    - Users scanned
> 