## Step 4.0 - Create a Device Access Project

Return to the [Device Access Console](https://console.nest.google.com/device-access/project-list) (hint: open this link in a new browser window).

1. At the Console home screen, select **&oplus; Create project**.
2. Fill out each screen in the creation process:

| Screen 	| Instructions 	|
|-	|-	|
| ![Project Name](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-project-step-01.png) 	| **1. Enter a name for your project.** <br> <br> &#9726; This can be any name you would like to use to describe the project.  <br>  &#9726;  Press Next once you have entered your project name... 	|
| ![OAuth ID](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-project-step-02.png) 	| **2. Enter the OAuth 2.0 Client ID.**  <br> <br>   &#9726; This was generated when you were setting up your Google Cloud Platform in [Step 3.6](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#step-30---enable-the-sdm-api--get-oauth-client-id). <br>   &#9726;  If you didn't copy your OAuth Client ID earlier, you can find it in the credentials.json file you downloaded. <br> &#9726;  Your ID should have a series of numbers and letters ending with _.app.googleusercontent.com_ <br>  &#9726;  **Don't** skip this step. <br>  &#9726;  Once you have copied and pasted your ID, click Next to enable events... 	|
| ![Enable Events](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-project-step-03.png) 	| **3. Enable Events for this project. (optional)** <br>  <br> &#9726;  Click the Enable events radio button. <br>  &#9726;  Events are managed by Google Cloud Pub/Sub (subscription).  <br>  &#9726; This provides for asynchronous updates of all devices and structures authorized for your project. <br> &#9726;  They can always be disabled later from the Device Access Console. <br>  &#9726;  Click the Create project button; the Device Access Console project detail screen will be displayed for your newly created project. <br> <br>  **Note:** While this is optional, if you want to be notified of events from your cameras or thermostats, then you should enable them here.  Step 7.0 will guide you through the setup for the pub/sub configuration.
| ![Device Access Console Project Detail](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/device-access-console-project-2.png) | **4. Device Access Console Project Details.** <br>  <br> &#9726;  Your new project details should look something like this screen shot. <br> &#9726; Take note of your **Project Id**, this is needed for the binding configuration file.  <br> &#9726; You can also find your OAuth **Client ID** listed here, this is needed for the binding configuration file. <br> <br> **Note:** This is defined as a _sandbox_ project which is fine for personal use.  Sandbox projects are limited to 25 users across 5 structures.  Structures are multiple locations in the Nest app - (.e.g. Home, Vacation Home, etc. depending on how you group your devices) |

#### Binding configuration parameter: projectId, clientId ####
The Project ID and OAuth client ID are used in the binding configuration file ([nestdeviceaccess.cfg](https://github.com/bhigg-code/openhab-addons/blob/2.5.x/bundles/org.openhab.binding.nestdeviceaccess/cfg/nestdeviceaccess.cfg))

Make note of the **Project ID**, it is used in OAuth and SDM API calls. It is specific to your Device Access project which can be found on the [Device Access Console](https://console.nest.google.com/device-access/project-list) for the project.

-------------------------

| [&#10096; &#10096; &#10096; Step 3.0 -  Enable SDM API ](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#step-30---enable-the-sdm-api--get-oauth-client-id) | [HOME](https://github.com/dschoepel/NestOnOpenhab/wiki#nest-on-openhab---step-by-step-guide) | [ Step 5.0 - Authorize Account &#10097; &#10097; &#10097;](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#step-50---authorize-an-account) | 
| :--- | :---: | ---: | 




