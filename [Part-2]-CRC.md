# Part 2 - CRC

## Profile

### User
| Responsibilities | Collaborators|
|------------------|-----------------------------------------------------------|
| Stores information that uniquely identifies a user (ie. Device ID, username) |UserProfile|
| Can be displayed in the leaderboard showing username, rank, and high score and low score | QRCode|
| | Leaderboard |
| | QRScanner |

| Collaborators |
|---------------|
| UserProfile |
| QRCode |
| Leaderboard |
| QRScanner |

### QRCode
| Responsibilities |
|------------------|
| Stores information about the physical QR code scanned (its hash, its score, etc.) |

| Collaborators |
|---------------|
| QRScanner (is created by it) |
| User|

### UserProfile
| Responsibilities |
|------------------|
| Represents the user as they appear to others
Contains the gallery of all QR codes displayed on profile
Maintains all of the interactions with other users|

| Collaborators |
|---------------|
| User
QRGalleryItem|

## Search

### SearchBar
| Responsibilities |
|------------------|
| Holds a user-entered query for searching for usernames |

| Collaborators |
|---------------|
| User(inputs) |

### QRGalleryItem
| Responsibilities |
|------------------|
| Represents a QR code gallery item on a user’s profile
Users can interact with it by leaving comments |

| Collaborators |
|---------------|
| User (shows up on profile)
QRCode (it’s a wrapper for QR code with more stuff) |

### Comment
| Responsibilities |
|------------------|
| Represents an interaction between a user and a specific QRCode |

| Collaborators |
|---------------|
| QRGalleryItem |
| UserProfile |

## Scan

### QRScanner
| Responsibilities |
|------------------|
| Accesses user’s camera/photos and scans QR codes |

| Collaborators |
|---------------|
| QRCode (creates them) |

## QR Map

### QRMap
| Responsibilities |
|------------------|
| Display the location of the QRCodes that are available |

| Collaborators |
|---------------|
| QRCode (need description of each QRCode shown on the map) |

## User Leaderboard

### User Leaderboard
| Responsibilities |
|------------------|
| Display users with the highest cumulative scores |

| Collaborators |
|---------------|
| User (list of users) |

## QR Leaderboard

### QR Leaderboard
| Responsibilities |
|------------------|
| Display the QRCode with the highest scores |

| Collaborators |
|---------------|
| QR (list of QR) |