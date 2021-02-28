## Step 5.0 - Authorize an Account ##

With your Google Cloud Platform (GCP) and Device Access projects created, the next steps walk you through Google account authorization of your supported Google Nest devices for the Smart Device Management (SDM) API.

### Step 5.1 - Link your account ### 

To view structures and devices, you must link a Google account to your Device Access project using the Partner Connections Manager (PCM). PCM allows the user to grant permission to allow developers to access their structures and device data.

This step will utilize your _web browser_ to generate an authorization code for your Nest devices.  

The code will be used in Step 5.2 to generate an access and refresh token needed to authorize the SDM API to retrieve status/events and change settings on your Nest devices.

For this step you will need your **projectId** and your OAuth **clientId** to build a URL that you will paste into your web browser.  

Google has made it a bit easier to build this URL on the Quick Start Guide page for [Authorizing an Account](https://developers.google.com/nest/device-access/authorize) (use this link to go to the page where they have provided a code block, paste your **projectId** and **clientId** into the URL where you see the red prompts, then copy the URL so it can be pasted into your web browser's address bar).

**URL code block:**

    https://nestservices.google.com/partnerconnections/project-id/auth?
    redirect_uri=https://www.google.com&
    access_type=offline&
    prompt=consent&
    client_id=oauth2-client-id&
    response_type=code&
    scope=https://www.googleapis.com/auth/sdm.service

After pasting the URL into your web browser's address bar, hit Enter to begin the account linking process outlined on the "Link your account" section of the Quick Start Guide -> [Authorize an Account](https://developers.google.com/nest/device-access/authorize) page. 

The instructions are very clear what on you need to do; your goal is to get to step 6, _this is the least obvious part_, and capture the Authorization Code that they send back in the URL of the address bar.

| Step | Description | Screen Shot |
| - | - | - |
| 1. Open link in web browser | Use the code block to build a URL with your **projectId** (from Step 4.0) and **clientId** (from Step 3.0); copy and paste the URL into web browser address bar and press Enter. | ![URL Code](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/link-account-01.png)|
| 2-3. Choose Account/Nest permissions | If you have entered a valid projectId and clientId, the Partner Connections Manager will be called and will display the Google Nest Permissions screen for the Nest devices associated with your acccount. <br> <br> &#9726; All devices that are supported by the SDM API will be listed <br> &#9726; Use the toggle button to link them to the project you created in Step 4.0. <br> &#9726; Initially I recommend you set all the toggle buttons to "ON".  <br> &#9726; You will be able to return to the Partner Connection Manager later if you decide to change these settings. <br> &#9726; When your ready, click on the NEXT button | ![Device Permissions](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/nest-device-permissions-01.png)|
| 4. Choose account | On the **Choose an account to continue to _Project Name_** screen, where Project Name is the name of your Google Cloud Platform project. <br> <br> &#9726; Select the Google account you wish to authorize for the SDM API. <br> &#9726; Use the same Google account as before. | ![Choose Account](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/choose-an-account-1.png)|
| 5. Allow project access to account | After clicking/selecting the Google account, you may see a warning screen prior to reaching the Confirm Your Choices screen.  If this happens: <br> <br> &#9726; Click on the `advanced` link. <br> &#9726; A second warning will be displayed.  <br> &#9726; Click on the `Go to "your GCP Project Name"` link to continue to the Confirm your address screen.  <br> <br> On the Project Name wants to access your Google Account screen, click the Allow button to give the project permission to access your Google account. <br> <br> **Note:** The screen shot won't look exactly like yours since this is the second time I went through these steps. | ![Allow Access](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/choose-an-account-2.png) ![Allow Access](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/allow-access-confirm-0.png) ![Allow Access](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/allow-access-confirm-2.png)|
| 6. Copy authorization code | You should be redirected to https://www.google.com. The Authorization Code is returned as the code parameter in the URL, which should be in this format: <br> ![Authorization Code](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/authorization-code-1.png) <br> Be sure to copy the URL and paste it somewhere like a text file or notepad so you can cut the Authorization code from it and use it for the next Step 5.2. <br> <br> &#9726; The Authorization code is found between the "...code=" and the "&scope..." part of the URL. <br>  &#9726;  This is a one time use code, you can repeat these steps again if you need to generate a new code and request new tokens. | ![Authorization Code](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/authorization-code-2.png) |
 
>**NOTE:** In the following steps, you will need to enter `curl` commands from a command line interface on your system.  
> - These work best if you can use a Linux based operating system. Typically, if you don't have console access, you would SSH into your system to execute commands on the command line interface (CLI).
> - If you need to use a Windows PC, you can try these from the command line, but for https you will need to enclose the URL in double quotes (") rather than single quotes (').  I have not had success with this, so try at your own risk.
> - On Windows/MAC you could also install git which has a command line interface (bash) where you can run the commands.  Here is one link to instructions to [Install Git](https://github.com/git-guides/install-git).  I have had success with this approach.


### Step 5.2 - Get an access token ###
In this step we will use the authorization code you copied from the URL in the account linking Step 5.1 to retrieve an access token that you will use to call the SDM API.

Similar to the previous step, Google has made it a bit easier to build the `curl` commands on the Quick Start Guide page for [Authorizing an Account](https://developers.google.com/nest/device-access/authorize) (use this link to go to the page where they have provided a code blocks for each `curl` command in the **"Get an access token"** section.  Paste your values in the command where you see the red prompts, then copy the command so it can be pasted into your terminal screen and executed.


| Step | Description |
| - | - |
| 1. Request access and refresh tokens. | Open a terminal and run the following curl command, replacing oauth2-client-id and oauth2-client-secret with the **clientId** and **clientSecret** from your [GCP Credentials](https://console.developers.google.com/apis/credentials), and **authorization-code** with the code you received in the previous step. <br> <br> This command's URL has some embedded carriage returns that will prevent it from working when you paste it into your terminal command line. To fix this: <br> <br> &#9726; Paste the curl command into a notepad or text editor. <br> &#9726; At the end of each line, hit the delete key to remove the carriage return. <br> &#9726; When your done, the command URL should be one continuous string of characters. <br> &#9726; Then paste the updated `curl` command into your terminal and press Enter. <br>  <br> ![Token Request](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/curl-token-request-2.png) <br> The **clientId** and **clientSecret** can be found on the [GPC Credentials Page](https://console.developers.google.com/apis/credentials). Click on the name of your OAuth 2.0 Client ID to open a detail screen that displays these values and also has a link to download the `.json` file that you need to store in the **services** folder in your **openHAB-conf** (configuration) folder. |
| 2. Copy access and refresh tokens | Google OAuth returns two tokens, an access token and a refresh token: <br> ![OAuth Response](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/tokens-response-example-1.png) <br> **IMPORTANT:** Copy both these values (minus the double quotes) to a notepad or text file. <br> The access token is used to call the SDM API and the refresh token is used to get a new access token. |


### Step 5.3 - Complete Authorization -> Make a device list call ###
Authorization is not complete until you make your first [devices.list](https://developers.google.com/nest/device-access/reference/rest/v1/enterprises.devices/list) call with your new access token. This initial call finishes the authorization process and enables events if you've already set up a Pub/Sub subscription (i.e. enabled events for your device access project).

&#9888; **This call is required as part of authorization.** Until this call is made:
- The authorized project will not appear on the Partner Connections Manager.
- Events will not be published.

Similar to the previous step, Google has made it a bit easier to build the `curl` commands on the Quick Start Guide page for [Authorizing an Account](https://developers.google.com/nest/device-access/authorize) (use this link to go to the page where they have provided a code blocks for each `curl` command in the **"Make a device list call"** section.  Paste your values in the command where you see the red prompts, then copy the command so it can be pasted into your terminal screen and executed.


| Step | Description |
| - | - |
| 1. Device list call | Use `curl` to make this call for the `devices` endpoint to complete the authorization process.  Paste your projectId value in the "project-id" prompt and the access token you saved from Step 5.2 into the access-token prompt.  Copy the resulting command, paste into your terminal and press Enter: <br> ![Device List Call](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/device-list-call-1.png) <br> Your command should look something like this when you have entered your projectId and authorizationToken (access token): <br> ![Device List Call Example](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/device-list-call-2.png) <br> A successful call returns a list of devices linked to your Device Access project. Each device has its own unique list of available traits. These are returned in a `.json` file format and will contain entries for each device you activated in step 5.1 using the Partner Connections Manager: <br> ![Device List Call Success](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/device-list-call-3.png) <br> An example of the output returned below for a Thermostat: <br> ![Device List Call Response Example](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/device-list-call-5.png) |
| 2. Refreshing an access token | Since access tokens for the SDM API are only valid for 1 hour (3599 seconds), as noted in the `expires_in` parameter returned by the `curl` command above in Step 5.2. If your access token expires, you may need to use the refresh token to get a new one. <br> <br> The command is similar to the access token one, except that you use a different `grant_type`. <br> <br> Open a terminal and run the following `curl` command, replacing **_oauth2-client-id_** and **_oauth2-client-secret_** with the [clientId](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#binding-configuration-parameter-clientid-clientsecret) and [clientSecret](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#binding-configuration-parameter-clientid-clientsecret) from your [GCP Credentials](https://console.developers.google.com/apis/credentials), and **_refresh-token_** with the code you received when initially getting the access token in Step 5.2 above: <br> ![Refresh Token Command](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/refresh-token-1.png) <br> <br> Google OAuth returns a new access token shown in the example below: <br> ![New Access Token](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/refresh-token-3.png) <br> **IMPORTANT:** The Nest Device Access Binding will use the access and refresh tokens you place in the nestdeveaccess.cfg configuration file to keep the access token up to date, there is no need for you to manually do this once you active the binding.

&#9995; At this point, if you decided not to enable device Event notifications, you have collected enough information to implement the Nest Device Access binding for openHab.  Now that you are familiar with Google's Quick Start Guide and editing `curl` commands you might want to go through the section titled "[Use the API](https://developers.google.com/nest/device-access/use-the-api)" to better understand how the SDM API works.

&#128276; If you decided to enable device Event notifications, continue on with Step 6.0 to create the parameters that you will need to include in the nestdeviceaccess.cfg file. 


#### Binding configuration parameter: authorizationToken, refreshToken ####
The binding configuration file ([nestdeviceaccess.cfg](https://github.com/bhigg-code/openhab-addons/blob/2.5.x/bundles/org.openhab.binding.nestdeviceaccess/cfg/nestdeviceaccess.cfg)) refers to the:
- access-token as the authorizationToken 
- refresh-token as refreshToken  

-------------------------

| [&#10096; &#10096; &#10096; Step 4.0 - Device Access Project ](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-4.0---Create-a-Device-Access-Project#step-40---create-a-device-access-project) | [HOME](https://github.com/dschoepel/NestOnOpenhab/wiki#nest-on-openhab---step-by-step-guide) | [Step 6.0 - Subscribe To Events  &#10097; &#10097; &#10097;](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-6.0---Subscribe-To-Events#step-60---subscribe-to-events) | 
| :--- | :---: | ---: | 






