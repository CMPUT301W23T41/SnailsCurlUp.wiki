# How to Set up the Project
This is a guide for how to get certain parts of the project up and running so you can use it locally.
In particular, this guide is focused on how to get certain API interactions working, such as Firestore and Google Maps API.

## How to Set up Firestore
1. Get a copy of the `google-services.json` file, which contains the **SECRET** API key needed to interface with our database.
2. Copy the file into `/app/` (that is, the directory should look like `/SnailsCurlUp/app/google-services.json`)

## How to Set up Google Maps API (WIP)
1. In order to get access to the Google Maps, you will need to find the SHA1 hash of your Android Studio installation project in order to get verified by the Google Maps API for access while in development mode. To do this, do the following:

  a. In Android Studio, open up the "SnailsCurlUp" project.

  b. On the righthand edge of the window, there is a tab called "Gradle". Open this tab by clicking on it.

  c. In the new panel that opens on the righthand side of the window, look for an elephant icon in the top-left corner of the window. The tooltip for this icon should say "Execute Gradle Task" when hovered over.

  d. In the console window that pops up after clicking the icon, type in `gradle signingreport` and press ENTER. This runs a Gradle operation that produces some information that will be needed.

  e. In the console window along the bottom that pops up after the Gradle operation, scroll up until you find a line that starts with "SHA1". It should have a really long value on it of the form `00:11:22:33:44:55:66:77:88:99:AA:BB:CC:DD:EE:FF`, where all the digits will be randomized. Copy this value and send it to me (Zgell) over Discord.

2. After getting the SHA1 hash in Step 1, I will add your credentials to the API on my end through the Google Maps API console. Changes may take a few minutes to reflect.

3. Add the line `MAPS_API_KEY=[key-here]` into the `local.properties` file, where `[key-here]` is the **SECRET** API key. You can get this secret API key from me over Discord.

4. Make sure that you have the `google-services.json` file in the `/app/` folder as discussed in the setup for the database operations.

5. Try to run/build the application, or trigger a Gradle build. This will get everything else you need prepped.

6. Try to run the app and make sure the map works.