## Step 3.0 - Enable the SDM API & Get OAuth Client ID

Access to the SDM API is provided through the Google Cloud Platform. To enable the API and authorize a Google account with a supported Nest device, you'll need a Google Cloud Platform (GPC) project.  

>**Note:** The project created here is different than the one you will create in Step 4.0; it is needed to utilize the Google Cloud Platform and the SDM API.

If your going through this for the first time, you should go to the Device Access-> Quick Start Guide -> [1. Get Started](https://developers.google.com/nest/device-access/get-started) page, scroll down until you see the **Enable the API and get an OAuth 2.0 Client ID** button in the "Set Up Google Cloud Platform" section.

| Example Screen Shot | Step Instruction |
| ------------------- | ---------------- |
| ![Enable](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/Enable-SCM-API-00.png) | 1. Once you click on the button, a set of prompts will be displayed for you to provide the information needed to enable the API and create your ID. <br> |
| ![Enable](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/Enable-SCM-API-01.png) | 2. Assuming this is your first time and you don't have any Google Cloud Projects defined, you will want to select the _+ Create a new project_ option which will bring up the next screen asking you to specify a new project name. <br> |
![Enable](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/Enable-SCM-API-02.png) | 3. You can provide any name that makes sense to you or use the name I specified in this example (i.e. NestDeviceAccess) and click NEXT... <br> |
| ![Enable](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/Enable-SCM-API-03.png) | 4. Enter a Name for your OAuth client screen that makes sense for what your giving access to.  You can make up any description you would like, it can always be changed later, or use the one I used in this example and click NEXT...  <br>|
| ![Enable](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/Enable-SCM-API-04.png) | 5. Select or type the details exactly as they are shown in the screen shot. <br> <br> &nbsp; &nbsp; &#9726; When it asks "Where are you calling from?", select **Web Server**. <br>  &nbsp; &nbsp; &#9726; Enter _https://www.google.com_ as the value for **Authorized redirect URIs**. <br> <br> Click CREATE to accept these entries and display your new client ID information. <br> |
| ![Enable](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/Enable-SCM-API-05.png) | 6. **Do Not** close this screen until you have done these three (3) things... <br>  &nbsp; &nbsp; **i.** Download the json formatted file with your OAuth credentials <br>  &nbsp; &nbsp; **ii.** Save your Client Secret copying it to the clipboard by clicking on the &#x2398; symbol and pasting in the same text file <br> &nbsp; &nbsp; **iii.** Save your Client ID copying it to the clipboard by clicking on the &#x2398; symbol and pasting in a text file |

#### Binding configuration parameter: clientId, clientSecret, serviceAccountPath ####
The OAuth Client ID, Client Secret, serviceAccountPath are used in the binding configuration file ([nestdeviceaccess.cfg](https://github.com/bhigg-code/openhab-addons/blob/2.5.x/bundles/org.openhab.binding.nestdeviceaccess/cfg/nestdeviceaccess.cfg))

These can be found on the [GPC Credentials Page](https://console.developers.google.com/apis/credentials). Click on the name of your OAuth 2.0 Client ID to open a detail screen that displays these values and also has a link to download the `.json` file that you need to store in the **services** folder in your **openHAB-conf** configuration folder (`/etc/openhab2/services/`).  This filename (including the fully qualifed path for the file) will be referenced by the **serviceAccountPath** parameter in the nestdeviceaccess.cfg file.

-------------------------

| [&#10096; &#10096; &#10096; Step 2.0 -  Activate Nest Device(s) ](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-2.0---Activate-a-supported-Nest-device-with-a-Google-account#step-20---activate-a-supported-nest-device-with-a-google-account) | [HOME](https://github.com/dschoepel/NestOnOpenhab/wiki#nest-on-openhab---step-by-step-guide) | [ Step 4.0 - Device Access Project &#10097; &#10097; &#10097;](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-4.0---Create-a-Device-Access-Project#step-40---create-a-device-access-project) | 
| :--- | :---: | ---: | 



