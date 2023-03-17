This page documents the way that our database is structured. This is to be used by anyone developing features that involve the database in some way so that your database requests are aligned with what's expected.

# Collections

## Users
Represents all of the accounts created by human users for the application.

__Fields:__
- `username`
- `email`
- `phone_number`
- `number_of_qr_codes_scanned`
- `total_score`
- **Collection:** References to QRInstances that the user owns

## QRInstances

Represents a singular QR code that a specific user has scanned. For example, if two different users scan the same real-world QR code, that QR code would be logged twice in the database: once for User 1 and once for User 2.

__Fields:__
- `data` (the hash of the QR code scanned)
- `owner` (reference to User)
- `timestamp` (when the QR code was recorded)
- `photo` (the photo of where the QR code was captured)
- `location` (a reference to the MapMarker where the QR code was captured)
- **Collection:** Comments
  - `username` (user who posted the comment)
  - `content` (the contents of the comment)
  - `timestamp` (when the comment was posted)

## MapMarkers

Represents a geolocation of a real-world QR code to be scanned by users. This can be created when a user specifies the location of a QR code and it is not nearby any other markers that yield the same type.

__Fields:__
- `type` (reference to the AbstractQR that dictates the type of QR users get when scanning)
- `location` (a GeoPoint that provides longitude/latitude of where to place this marker)
- `qr_name` (name of the QR code, to be displayed on the map when user interacts with marker)
- `qr_score` (score of the QR code, to be (approximately) displayed on the map when user interacts with marker)

## AbstractQRs

Represents a type of QR code that can be scanned. For example, if two different users scan the same real-world QR code, it would show up once in this collection because it's the same type and duplicates aren't necessary.

__Fields:__
- `data` (Hash of the QR code, same as what's contained in QRInstance)
- `first_user` (first User to scan this type of QR code)