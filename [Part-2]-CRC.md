# Part 2 - CRC

## Profile

### User
| Responsibilities | Collaborators|
|------------------|-----------------------------------------------------------|
| Stores information that uniquely identifies a user (ie. Device ID, username) |UserProfile|
| Can be displayed in the leaderboard showing username, rank, and high score and low score | QRCode|
| | Leaderboard |
| | QRScanner |


### QRCodeUniqueCard
| Responsibilities | Collaborators |
|------------------|---------------|
| Stores information about the physical QR code scanned (its hash, its score, etc.) | QRScanner (is created by it) |
| | User|


### ProfilePicture
| Responsibilities | Collaborators |
|------------------|---------------|
| Represents Profile Picture of User |CreateAccountPage|
|Can be displayed and/or modified as in CreateAccountPage, LoginPage, MyProfilePage, ... |LoginPage|
|Stores photo of ProfilePicture | User|
|handles uploading,changing,deleting the photo stored as ProfilePicture |MyProfilePage|






## Search

### SearchBar
| Responsibilities |Collaborators |
|------------------|---------------|
| Holds a user-entered query for searching for usernames | User(inputs) |



### QRGalleryItem
| Responsibilities | Collaborators |
|------------------|---------------|
| Represents a QR code gallery item on a user’s profile|  User (shows up on profile)|
Users can interact with it by leaving comments |QRCode (it’s a wrapper for QR code with more stuff) |


***** Proposed modifacation to  QRGalleryItem ************
QRGalleryCardVIewItem
| Responsibilities | Collaborators |
|------------------|---------------|
| Represents a Visual QR code gallery item on a user’s profile|  User (shows up on profile)|
Users can interact with it by leaving comments |QRCode (it’s a wrapper for QR code with more stuff) |


### Comment
| Responsibilities | Collaborators |
|------------------|---------------|
| Represents an interaction between a user and a specific QRCode | QRGalleryItem |
| | UserProfile |


## Scan

### QRScanner
| Responsibilities | Collaborators |
|------------------|---------------|
| Accesses user’s camera/photos and scans QR codes | QRCode (creates them) |


## QR Map

### QRMap
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the location of the QRCodes that are available | QRCode (need description of each QRCode shown on the map) |


## User Leaderboard

### User Leaderboard
| Responsibilities | Collaborators |
|------------------|---------------|
| Display users with the highest cumulative scores | User (list of users) |


## QR Leaderboard

### QR Leaderboard
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the QRCode with the highest scores | QR (list of QR) |


## Startup-Pages

### StartupPage
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the Apptitle | Login Page |
| Display buttons for to Create Account or Log in| CreateAccountPage |
| Navigate to  LoginPage or CreateAccount Page based on pressing of Create Account or Log in button|  |


### CreateAccountPage
| Responsibilities | Collaborators |
|------------------|---------------|
| Show ProfilePicture of User| ProfilePicture |
| Display and accept Input for Username, Email, Phonenumber Fields | User |
| Display Button to Create Account| MyProfilePage |
| Navigate to User MyProfilePage on the press of Create Account button|| 

### LoginPage
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the Apptitle |ProfilePicture  |
| Upload and Displays ProfilePicture of User| User |
| Display and accept Input for Username Field for User to enter their Username|MyProfilePage |
| Display button for User to Login into their Account| |
| Navigate to User MyProfile page on click of Login button | |



## Profile-Pages
### MyProfilePage
| Responsibilities | Collaborators |
|------------------|---------------|
| Upload and Show ProfilePicture of User| User |
| Show Username, Total Score, and Number of Qr Codes Scanned of a User | User |
| Display the Apptitle |  |
| Upload and Show ProfilePicture of User| ProfilePicture |
| Display Field for User to enter their Username| User|
| Display button for User to Login into their Account| MyProfilePage|
| Navigate to  USer MyProfile page on click of Login button | |

### MyProfilePage
| Responsibilities | Collaborators |
|------------------|---------------|
| Upload and Show ProfilePicture of User| User |
| Show Username, Total Score, and Number of Qr Codes Scanned of a User | User |
| Display the Apptitle |  |
| Upload and Show ProfilePicture of User| ProfilePicture |
| Display Field for User to enter their Username| User|
| Display button for User to Login into their Account| MyProfilePage|
| Navigate to  USer MyProfile page on click of Login button | |

### QRCodeUniqueVisual
| Responsibilities | Collaborators |
|------------------|---------------|
| Upload and Show ProfilePicture of User| User |
| Show Username, Total Score, and Number of Qr Codes Scanned of a User | User |
| Display the Apptitle |  |
| Upload and Show ProfilePicture of User| ProfilePicture |
| Display Field for User to enter their Username| User|
| Display button for User to Login into their Account| MyProfilePage|
| Navigate to  USer MyProfile page on click of Login button | |
