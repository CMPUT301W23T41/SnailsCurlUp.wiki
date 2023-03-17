# How to Set up the Project
This is a guide for how to get certain parts of the project up and running so you can use it locally.
In particular, this guide is focused on how to get certain API interactions working, such as Firestore and Google Maps API.
Since all of these APIs are intertwined within the application (ie. map component depends on Firebase to load map markers), you'll need to do everything on this page in order to get the application running.

1. Clone this repository into a folder called `SnailsCurlUp` (done so automatically with `git clone https://github.com/CMPUT301W23T41/SnailsCurlUp.git`)
2. Open the repository (the entire SnailsCurlUp) folder in Android Studio. Do NOT open the "app" subfolder (Android Studio recognizes this as an app but this will not work).

In order to get access to the Google Maps API, you need to register the SHA1 hash of your Android Studio installation with the Google Maps API dashboard. Since this is only currently controlled by one member (Zgell), you have to get this hash and send it to me (Zgell). 
**NOTE:** If you reinstall Android Studio for whatever reason, you will need to redo this step!

3. In Android Studio, click on the tab on the righthand side of the screen titled "Gradle".
<img width="1297" alt="gmapsapi_1" src="https://user-images.githubusercontent.com/56177399/225963710-c8cd423c-7733-4e01-ae66-b4d06a9965fb.png">

4. A window will appear on the righthand side of the screen. Click on the Gradle icon in the top-left corner.
<img width="1280" alt="gmapsapi_2" src="https://user-images.githubusercontent.com/56177399/225963805-410e8b22-1726-4003-a1ba-3bf8e63fc74d.png">

5. A new prompt will appear that lets you type in Gradle commands. You'll want to type in `signingreport` so that the field says `gradle signingreport`. Press ENTER when you have done so.
<img width="1280" alt="gmapsapi_3" src="https://user-images.githubusercontent.com/56177399/225964079-67ad5272-d20c-4162-9225-2bf23a88cab9.png">

6. In the terminal window on the bottom, it will run a Gradle operation that will take a minute. Once this operation is done, scroll up in the window a little bit until you find a row that starts with `SHA1`. Copy the value in this row. It should take the form `00:11:22:33:44:55:66:77:88:99:AA:BB:CC:DD:EE:FF`. Send this value to me over Discord or over email (`zgellner@ualberta.ca`). Without this value, I cannot validate your Android Studio project with the Google Maps API and the map component will not load (or worse, the project may not build). *I know this is kind of annoying but unfortunately that's how Google designed their API security system, so blame Google, not me.*
<img width="1280" alt="gmapsapi_4" src="https://user-images.githubusercontent.com/56177399/225965179-618fb28c-c2ca-45fd-bf2f-d03afded339c.png">

7. After getting the SHA1 hash, don't forget to set your Gradle action back to running the app. Click on the dropdown menu at the top of the Android Studio window, and set it back to "app".
<img width="472" alt="gmapsapi_7" src="https://user-images.githubusercontent.com/56177399/225965304-5edf040a-61ac-4cc0-bcd8-85d69ce5fd88.png">

The next step is to install the Google Maps API key. In addition to having your project registered in the Maps API console, you also need an API key.

8. Open the `local.properties` file (found under the Gradle Scripts folder) and insert the line `MAPS_API_KEY=[your-api-key-here]` at the bottom of the file. The exact line needed can be obtained inside of the group chat or you can request it over email at `zgellner@ualberta.ca`.
<img width="725" alt="gmapsapi_6" src="https://user-images.githubusercontent.com/56177399/225965587-126035ac-e50b-436e-b3af-b63ea0e185f7.png">

After this, the last step is to get the credentials required to access the Firebase database. **The project will not build without this**!

9. Open the SnailsCurlUp folder in your system's file explorer, and open the `/app/` folder. Inside this folder, copy the `google-services.json` file (can be accessed through our group chat or you can email me at `zgellner@ualberta.ca` for it) into this folder so that it looks like the following:
<img width="845" alt="gmapsapi_5" src="https://user-images.githubusercontent.com/56177399/225966280-88b23c07-38c5-4347-8c4d-87db6e898f84.png">

10. After all this is done, rebuild the project in Android Studio and launch the project. This may take a few minutes for the first time as Android Studio will have some new plugins to download (namely the "secrets" plugin used to dynamically insert the API into the app's manifest at runtime, for security purposes).

11. If you have any issues, contact me at `zgellner@ualberta.ca` or over Discord.
