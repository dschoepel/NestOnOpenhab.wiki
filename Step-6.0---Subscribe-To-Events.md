## Step 6.0 - Subscribe To Events  ##

Events are asynchronous and managed by Google Cloud Pub/Sub, in a single topic per Project. Events provide updates for all devices and structures and receipt of events is assured as long as the access token is not revoked by the user and the event messages have not expired.

Events are an optional feature of the Smart Device Management (SDM) API. They can easily be implemented and verified by using your [Google Cloud Platform (GCP)](https://console.cloud.google.com/home/dashboard) project.

&#9888; **This step assumes you have enabled Events for your Device Access Project.** &nbsp; If you have not enabled Events or are not sure why you should do this:
- See [Step 4.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-4.0---Create-a-Device-Access-Project#step-40---create-a-device-access-project); use the device access console to check if you have enabled events for your project.
- Events are sent by default for any change in the value of a [Trait Field](https://developers.google.com/nest/device-access/traits). They can also be sent in response to specific device actions or changes in resource assignments.
- The _NestDeviceAccess_ binding will look for these events and update the corresponding trait for each device (thing) configured in openHAB.

### Step 6.1 - Create a pull subscription ###

A pull subscription is where the **NestDeviceAccess** binding watches for and pulls queued nest device events (messages); which are then updated in openHab.  For example a thermostat temperature change, motion detected on a camera, or doorbell chime.  

There are a couple ways to set up a subscription; we will take a somewhat modified approach so that you can see how you can do this from the Google Cloud Platform Dashboard.

The command to be executed is described on the Device Access-> Quick Start Guide -> [4. Subscribe to Events](https://developers.google.com/nest/device-access/subscribe-to-events) section called "Create a pull request".  


![Open GPC Dashboard](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-subscription-0.png)

![Create subscription command](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-subscription-1.png)

![Create subscription command example](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-subscription-2.png)

![GPC Shell - Execute Command](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-subscription-3.png)





#### Binding configuration parameter: subscriptionId, pubsubProjectId ####
The subscriptionId and pubsubProjectId are used in the binding configuration file ([nestdeviceaccess.cfg](https://github.com/bhigg-code/openhab-addons/blob/2.5.x/bundles/org.openhab.binding.nestdeviceaccess/cfg/nestdeviceaccess.cfg)).



-------------------------

| [&#10096; &#10096; &#10096; Step 5.0 - Authorize an Account ](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#step-50---authorize-an-account) | [HOME](https://github.com/dschoepel/NestOnOpenhab/wiki#nest-on-openhab---step-by-step-guide) | 
| :--- | :---: |

