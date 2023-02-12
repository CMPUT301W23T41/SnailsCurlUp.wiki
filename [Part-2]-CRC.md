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


### UserProfile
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
