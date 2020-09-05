**WIP**

# Materials needed
* A Raspberry Pi (preferably running Raspbian) with a microSD card
* A NFC PN532 Reader that supports communication over UART (Here I'm using [Adafruit's PN532 Breakout Board](https://www.adafruit.com/product/364), but you can probably find other cheaper boards on eBay and Amazon)
* A UART to USB cable (most Serial cables)
* Raspberry Pi Camera (version shouldn't matter, but I used a v1)
* A Google Account

# Setting up Service Account Credentials
1. Go to the [Google API Console](https://console.developers.google.com) and create a new project by clicking Select a Project on the top bar and then clicking New Project on the top right of the project selection popup.
![Google API Project Selection Dialog](https://i.imgur.com/GAaklMe.png)
2. After the project has been created, select it through the top bar, click on "Enable APIs & Services", and then Search for and enable the Google Sheets API for your project.
![Enabling Google Sheets API](https://i.imgur.com/B4Hza3u.png)
3. After you've enabled the API, click on Credentials on the newly opened Google Sheets API Window, and click on "Create Credentials" on the top bar, and then click on "Service account".
![Creating Service Account](https://i.imgur.com/CEG9N3V.png)
4. Fill in an appropriate Account name, Service account ID, and description for the service account and then click Create.
