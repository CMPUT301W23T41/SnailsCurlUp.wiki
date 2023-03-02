# Part 2 - CRC

## Profile

### User
| Responsibilities | Collaborators|
|------------------|-----------------------------------------------------------|
| Stores information that uniquely identifies a user (ie. Device ID, username) |UserProfile|
| Can be displayed in the leaderboard showing username, rank, and high score and low score | QRCode|
| | Leaderboard |
| | QRScanner |


### QRCode
| Responsibilities | Collaborators |
|------------------|---------------|
| Stores information about the physical QR code scanned (its hash, its score, etc.) | QRScanner (is created by it) |
| | User|


### ProfilePicture
| Responsibilities | Collaborators |
|------------------|---------------|
| Display a User chosen Profile Photo | |
|Stores photo of ProfilePicture | User|
|handles uploading,changing,deleting the photo stored as ProfilePhoto||



### ProfilePicture
| Responsibilities | Collaborators |
|------------------|---------------|
| Represents the user as they appear to others| QRGalleryItem|
Contains the gallery of all QR codes displayed on profile | User|
Maintains all of the interactions with other users||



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
| Display buttons for User to Create Account or Log in| CreateAccountPage |
| Navigate to LoginPage or CreateAccount Page based on pressing of Create Account or Log in button| LoginPage |


### CreateAccountPage
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the Apptitle | ProfilePicutre |
| Display buttons for User to Create Account or Log in| Login Page |
| Display buttons for User to Create Account or Log in| |

### LoginPage
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the Apptitle |  |
| Upload and Show ProfilePicture of User| ProfilePicture |
| Display Input Text for User to enter their Username| User|
| Display button for User to Login into their Account| MyProfilePage|
| Navigate to MyProfile page on click of Login button | User|

## Profile-Pages
