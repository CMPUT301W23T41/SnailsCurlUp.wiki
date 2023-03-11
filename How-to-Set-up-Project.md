# How to Set up the Project
This is a guide for how to get certain parts of the project up and running so you can use it locally.
In particular, this guide is focused on how to get certain API interactions working, such as Firestore and Google Maps API.

## How to Set up Firestore
1. Get a copy of the `google-services.json` file, which contains the **SECRET** API key needed to interface with our database.
2. Copy the file into `/app/` (that is, the directory should look like `/SnailsCurlUp/app/google-services.json`)

## How to Set up Google Maps API (WIP)
1. Get added to the Google Maps API Console (this involves getting your SHA1 hash for your Android Studio installation to get access)
  a. Will elaborate on how to do this later
2. Add the line `MAPS_API_KEY=[key-here]` into the `local.properties` file, where `[key-here]` is the **SECRET** API key.