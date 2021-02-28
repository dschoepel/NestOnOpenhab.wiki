## Step 6.0 - Subscribe To Events  ##

Events are asynchronous and managed by Google Cloud Pub/Sub, in a single topic per Project. Events provide updates for all devices and structures and receipt of events is assured as long as the access token is not revoked by the user and the event messages have not expired.

Events are an optional feature of the Smart Device Management (SDM) API. They can easily be implemented and verified by using your [Google Cloud Platform (GCP)](https://console.cloud.google.com/home/dashboard) project.

&#9888; **This step assumes you have enabled Events for your Device Access Project.** &nbsp; If you have not enabled Events or are not sure why you should do this:
- See [Step 4.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-4.0---Create-a-Device-Access-Project#step-40---create-a-device-access-project); use the device access console to check if you have enabled events for your project.
- Events are sent by default for any change in the value of a [Trait Field](https://developers.google.com/nest/device-access/traits). They can also be sent in response to specific device actions or changes in resource assignments.
- The _NestDeviceAccess_ binding will look for these events and update the corresponding trait for each device (thing) configured in openHAB.

### Step 6.1 - Create a pull subscription ###

A pull subscription is where the **NestDeviceAccess** binding watches for and pulls queued nest device events (messages); which are then updated in openHab.  For example; a thermostat temperature change, motion detected on a camera, or doorbell chime.  

There are a couple ways to set up a subscription; we will take a somewhat modified approach so that you can see how you can do this from the Google Cloud Platform Dashboard.

The command to be executed is described on the Device Access-> Quick Start Guide -> [4. Subscribe to Events](https://developers.google.com/nest/device-access/subscribe-to-events) section called "Create a pull request".  

| Step | Instructions |
| :--- | :-- |
| 1. Build the create subscription command. | &#9726;  Open the link to the Device Access-> Quick Start Guide -> [4. Subscribe to Events](https://developers.google.com/nest/device-access/subscribe-to-events) section called "Create a pull request" in a separate window. <br>  &#9726;   Look for the `gcloud pubsub subscriptions create` command. <br>  &#9726; Enter a name for the subscription (this can be anything that makes sense to you) in the `subscription-id` prompt. <br>  &#9726; Copy the project id for your project from the [Device Access Console](https://console.nest.google.com/device-access/project/) and paste it into the `project-id` prompt. ![Create subscription command](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-subscription-1.png) |
| 2. Copy the create command. | &#9726; The command should look something like the screen shot below after you have pasted your values into the command. <br> &#9726; You will need to copy this command and paste it into the cloud shell termimal in the next step. <br> ![Create subscription command example](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-subscription-2.png) |
|3. Open the Google Cloud Platform Dashboard and open the Google Cloud Shell. | &#9726; Use this link; open the [Google Cloud Platform Dashboard](https://console.cloud.google.com/home/dashboard) in a separate tab/window in our browser. <br> &#9726; Verify that your cloud platform project name is selected and click on the _terminal_ button in the upper right side of the screen. <br> &#9726; The screen shot below should look similar to what you see except for the command shown... <br> ![Open GPC Dashboard](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-subscription-0.png) |
|4. Execute the `gcloud pubsub subscriptions create` command. | &#9726; Paste the `gcloud pubsub subscriptions create` command you built in step 1 into the terminal. <br> &#9726; Press Enter to execute the command and create the subscription. <br> ![GPC Shell - Execute Command](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-subscription-3.png) |
|5. Initiate events. | To initiate events for the first time once the Pub/Sub subscription has been created, make a call to list your devices as a one-time trigger.  Events for all structures and devices will publish after this API call: <br> ![Initiate Events](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-subscription-4.png) <br> &#9726; **Note:** _Depending on how long it took you to get to this step (tokens are valid for 1 hour) you may need to refresh your access token._   <br> &#9726; This is the same command you executed in [Step 5.3](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#step-53---complete-authorization---make-a-device-list-call); you will need your project id and authorization token to build this command.  <br> &#9726; You can execute this command from the Google Cloud shell terminal. |

&#128077; Now that you have created/activated event messages for your subscription, the following **Link:** [Google Cloud Platform - Pub/Sub](https://console.cloud.google.com/cloudpubsub/subscription) will take you to a list of your Pub/Sub subscriptions: &nbsp;  <br>
#### Binding configuration parameter: subscriptionId ####
![Google Cloud - Pub/Sub Subscriptions](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-subscription-5.png)
#### Binding configuration parameter: pubsubProjectId ####
![Google Cloud - Pub/Sub Subscriptions](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-subscription-6.png)

#### Binding configuration parameter: subscriptionId, pubsubProjectId ####
The subscriptionId and pubsubProjectId are used in the binding configuration file ([nestdeviceaccess.cfg](https://github.com/bhigg-code/openhab-addons/blob/2.5.x/bundles/org.openhab.binding.nestdeviceaccess/cfg/nestdeviceaccess.cfg)).

### Step 6.2 - Update [nestdeviceaccess.cfg](https://github.com/bhigg-code/openhab-addons/blob/2.5.x/bundles/org.openhab.binding.nestdeviceaccess/cfg/nestdeviceaccess.cfg) file ###

&#9989; You now have all the information you need to edit the NestDeviceAccess configuration file. &nbsp; For your reference, the table below lists each of the configuration parameters:


**Nest Device Access Configuration File Settings (nestdeviceaccess.cfg)**
| Parameter | Description | Step    |
| :--- | :--- | :---: |
| [projectId](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-4.0---Create-a-Device-Access-Project#binding-configuration-parameter-projectid)  | is the Google project provided through the project creation process and can be found on the [Device Access Console](https://console.nest.google.com/device-access/project-list) for the project | [4.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-4.0---Create-a-Device-Access-Project#step-40---create-a-device-access-project) |
|[clientId](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#binding-configuration-parameter-clientid-clientsecret) | is the Google OAuth 2.0 clientId for your application found here on the [GPC Credentials Page](https://console.developers.google.com/apis/credentials) | [3.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#step-30---enable-the-sdm-api--get-oauth-client-id) | 
| [clientSecret](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#binding-configuration-parameter-clientid-clientsecret) | is the Google OAuth 2.0 Client Secret used to fetch the initial and refresh accessTokens found here on the [GPC Credentials Page](https://console.developers.google.com/apis/credentials)| [3.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#step-30---enable-the-sdm-api--get-oauth-client-id) |
| [authorizationToken](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#binding-configuration-parameter-authorizationtoken-refreshtoken) | is used to authorize your devices with the project and provide the user with a unique refresh and first time access token | [5.2](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#step-52---get-an-access-token) |
| [refreshToken](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#binding-configuration-parameter-authorizationtoken-refreshtoken) | is used to get accessTokens from the application | [5.2](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#step-52---get-an-access-token) |
| **Optional** | **The following Three (3) parameters are only needed if you Enable events using a Pub/Sub subscription** | [6.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-6.0---Subscribe-To-Events#step-60---subscribe-to-events) |
| [serviceAccountPath](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#binding-configuration-parameter-clientid-clientsecret-serviceaccountpath) | is the information that is used to get pubsub information. The contents of the file are made and downloaded from the Google IAM Console | [3.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#step-30---enable-the-sdm-api--get-oauth-client-id) |
| [subscriptionId](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-6.0---Subscribe-To-Events#binding-configuration-parameter-subscriptionid-pubsubprojectid) | for the PubSub that was enabled. This is a named value when creating the pubsub subscription | [6.1](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-6.0---Subscribe-To-Events#step-61---create-a-pull-subscription) |
| [pubsubProjectId](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-6.0---Subscribe-To-Events#binding-configuration-parameter-subscriptionid-pubsubprojectid) | is the project identifier that was provided to you when creating the pubsub. ex nest-XXXXXXXXXX | [6.1](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-6.0---Subscribe-To-Events#step-61---create-a-pull-subscription) |


#### &#10102; Create a copy of the configuration file. ####
 &#9726; Open a text editor you are familiar with (I used Visual Studio Code for this example).
<br> &#9726; Open the link for the [nestdeviceaccess.cfg](https://github.com/bhigg-code/openhab-addons/blob/2.5.x/bundles/org.openhab.binding.nestdeviceaccess/cfg/nestdeviceaccess.cfg) file in a new browser tab/window, highlight all of the lines and copy the code.
<br> &#9726; The code block should look something like this: <br>
```cfg
# Configuration for the Nest Device Access Binding
#
# There is general project information for Google that must be provided in order to discover Nest products
# The configuration data is a per project configuration and can be changed by the user.
# A sandbox project created by Brian Higginbotham @BHigg was created and listed below for testing purposes only
# Use the project at your own risk for testing or create your own project through Google and enable the SDM APIs for individual use
# Note this project is limited in nature,a sandbox project, to 30 API calls/min by Google.
#
#
#projectId is the Google project provided through the project creation process
projectId=

#clientId is the Google clientId for your application
clientId=

#clientSecreat is the Google clientSecret used to fetch the initial and refresh accessTokens
clientSecret=

#authorizationToken is used to authorize your devices with the project and provide the user with a unique refresh and first time access token.
authorizationToken=

#refreshToken is used to get accessTokens from the application
refreshToken=

#ServiceAccount information that is used to get pubsub information. The contents of the file are made and downloaded from the Google IAM Console
#example: /home/homeam/Documents/Openhab-Nest-Integrations-708223a60202.json
serviceAccountPath=

#SubscriptionId for the PubSub that was enabled.. This is a named value when creating the pubsub subscription
subscriptionId=

#pubsubProjectId is a project identifier that was provided to you when creating the pubsub.. ex openhab-nest-int-XXXXXXXXXX
pubsubProjectId=

```

#### &#10103; Name and save the file. ####
&#9726; Paste the code into your editor.
<br> &#9726; Save the file as `nestdeviceaccess.cfg`; you can decide where, eventually you will need to place this in the **services** folder (`/etc/openhab2/services/`) of your openHAB 2 system.
<br> ![Paste Configuration Code Into Editor](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-nestdeviceaccess-file-1.png)

#### &#10104; Update the file with your parameters and save the file. ####
&#9726; Paste each of your parameters into the file based on the appropriate name; see screen shot below.
<br> &#9726; Re-save your file.
<br> &#9726; Copy your file to the `/etc/openhab2/services/` folder on your openHAB 2 system.  This folder may also be visible on your Windows/Mac as a mapped drive called openHAB-conf with a **services** subfolder.
<br> ![Paste Configuration Code Into Editor](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-nestdeviceaccess-file-2.png)
 
#### &#10105; Install the binding in the openHAB-addons folder. ####

Given that The Nest Device Access binding is under development and has not yet been ported to openHAB V3:
1. You will need to refer to the openHAB Community Topic - [Google Nest Device Access Console now available](https://community.openhab.org/t/google-nest-device-access-console-now-available/105404/185) for the details and the location of the latest version of the `.jar` file
2. You will need to download this file and save it in the openHAB-addons folder (`/usr/share/openhab2/addons/`)
<br> &#9726; The latest version, as of this writing, was posted on 17-Nov-2020 by Brian Higginbotham at this [Link](https://drive.google.com/file/d/18Wio6l7A8iKPnZiEMHGqDZVmNCPK4W43/view)
<br> &#9726; You can find the documentation for this binding on Brian's GitHub page titled [NestDeviceAccess Binding](https://github.com/bhigg-code/openhab-addons/tree/2.5.x/bundles/org.openhab.binding.nestdeviceaccess#nestdeviceaccess-binding)
<br> &#9726; _Please be sure to thank Brian for his work on this binding and provide feedback so he can continue to improve it_
3. Once the file is saved to the `addons` folder on your openHAB 2 system, it will be recognized and loaded.  If all is working as expected you should be able to see your Nest Devices are showing up in the Paper UI "Inbox". 

### Finale ###
Feel free to let me know if these instructions were helpful.

My intent is to improve/keep this information up to-date.  Constructive feedback is always welcome and can be provided on openHab's Community forum @ [Google Nest Device Access Console now available](https://community.openhab.org/t/google-nest-device-access-console-now-available/105404/185).

-------------------------

| [&#10096; &#10096; &#10096; Step 5.0 - Authorize an Account ](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#step-50---authorize-an-account) | [HOME](https://github.com/dschoepel/NestOnOpenhab/wiki#nest-on-openhab---step-by-step-guide) | 
| :--- | :---: |

