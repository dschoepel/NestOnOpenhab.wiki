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
![Google Cloud - Pub/Sub Subscriptions](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-subscription-5.png)

#### Binding configuration parameter: subscriptionId, pubsubProjectId ####
The subscriptionId and pubsubProjectId are used in the binding configuration file ([nestdeviceaccess.cfg](https://github.com/bhigg-code/openhab-addons/blob/2.5.x/bundles/org.openhab.binding.nestdeviceaccess/cfg/nestdeviceaccess.cfg)).

### Step 6.2 - Update [nestdeviceaccess.cfg](https://github.com/bhigg-code/openhab-addons/blob/2.5.x/bundles/org.openhab.binding.nestdeviceaccess/cfg/nestdeviceaccess.cfg) File ###


-------------------------

| [&#10096; &#10096; &#10096; Step 5.0 - Authorize an Account ](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#step-50---authorize-an-account) | [HOME](https://github.com/dschoepel/NestOnOpenhab/wiki#nest-on-openhab---step-by-step-guide) | 
| :--- | :---: |

