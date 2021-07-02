# Nest On openHAB - Step By Step Guide

Google announced the availability of their [Device Access Program](https://developers.google.com/nest/device-access) (September 2020) that allows users to access, control, and manage Google Nest devices using the Smart Device Management (SDM) API. The SDM API is the replacement for the [Works With Nest](https://blog.google/products/google-nest/updates-works-with-nest/) program that was "retired" August 31, 2019 and no longer supported by Google as part of their acquisition of Nest.   

This guide is intended to document the steps needed to enable this API so that it can be connected to the [NestDeviceAcces Binding](https://github.com/bhigg-code/openhab-addons/tree/dev/bundles/org.openhab.binding.nestdeviceaccess).

##  Considerations: The Google SDM API with Nest Device Access Binding

**1.** In order to use the SDM API, you will need to enable access to each of your supported devices.  If you are currently using the [OpenHAB Nest Binding](https://www.openhab.org/addons/bindings/nest/) and "Works With Nest" to connect your devices to openHAB, you would need to leave that program and migrate your Nest account to a Google account (i.e. your devices to the Google account). _Once you migrate accounts, this cannot be un-done!_

Information on migrating your Nest account can be found here - [FAQs about accounts for the Nest app](https://support.google.com/googlenest/answer/9297676?co=GENIE.Platform%3DiOS&hl=en&oco=0#accountmigration&accountmigration1&#accountmigration2&#accountmigration3&zippy=%2Chow-do-i-migrate-my-account).  Look for the FAQ titled "Migrating your Nest Account to a Google Account" and expand the FAQ to find the sub-topic titled "How do I migrate my account?"
 
**Supported Device List**
| [Nest Thermostat](https://developers.google.com/nest/device-access/api/thermostat)| [Nest Cam](https://developers.google.com/nest/device-access/api/camera) | [Nest Hello Doorbell](https://developers.google.com/nest/device-access/api/doorbell) | [Nest Hub Max](https://developers.google.com/nest/device-access/api/display)|
| --------------------- | ------------------- | -------------------- | --------------------|
| ![Thermostat](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/device-thermostat_480.png) | ![Camera](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/device-camera_480.png) | ![Hello Doorbell](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/device-hello_480.png) | ![Hub](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/device-hub-max_480.png) |
| Read state and change thermostat modes and setpoints. | Access camera livestreams and camera events | Know when the doorbell is pressed and see the related camera snapshot. | Access camera features of the display, such as livestreams and camera events. |
| [Thermostat guide](https://developers.google.com/nest/device-access/api/thermostat) | [Camera guide](https://developers.google.com/nest/device-access/api/camera) | [Doorbell guide](https://developers.google.com/nest/device-access/api/doorbell) | [Display guide](https://developers.google.com/nest/device-access/api/display) |
 
> **Note:** As of this writing, supported devices do not include Nest Protects. 

**2.** The Nest Device Access binding is under development.  It has been tested with thermostats; other API supported devices (camera and doorbell) are implemented but still require additional testing.  

**3.** The good news is that this binding has been ported to OpenHAB 3 and updated to inlcude the SDM API. These instructions assume you will install the NestDeviceAccess binding in a V3 release of openHAB using the SDM configuration.

**4.** Finally some basic assumptions to be sure you are prepared to move forward:
- Strongly recommend you have an environment you can test with
- You will need to have a basic understanding of how to read the logs, debug and be willing help test/troubleshoot
- Provide feedback about your experience on the openHab Community forum for this [Topic](https://community.openhab.org/t/google-nest-device-access-console-now-available/105404)
- Basic understanding of Linux command line interface (CLI)
  - Access and ability to execute commands on your system 
  - Setting up the SDM API requires you to execute commands to retrieve/refresh authorization keys and tokens
  - You may want to execute Curl commands to test access to your enabled devices and view their settings

## Step-By Step

The majority of this content is consolidated from the Google sites that walk you through the SDM setup steps to enable the API. These instructions will follow Google's outline and will hopefully remove some of the head scratching I went through trying to complete each step.

The configuration for NestDeviceAccess binding holds a number of parameters/settings that are needed to in order to discover and communicate with your Nest devices.  These parameters are stored in the Nest SDM Account thing.  The table below lists those parameters and identifies which of the steps below explain how to set up/determine that information.

**Nest Device Access SDM Configuration Settings**
| Parameter | Description | Step    |
| :--- | :--- | :---: |
| [Project ID](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-4.0---Create-a-Device-Access-Project#binding-configuration-parameter-projectid)  | **Required:** The UUID that identifies the SDM project in the SDM [Device Access Console](https://console.nest.google.com/device-access/project-list) for the project | [4.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-4.0---Create-a-Device-Access-Project#step-40---create-a-device-access-project) |
|[Client ID](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#binding-configuration-parameter-clientid-clientsecret) | **Required:** Identifies the Google OAuth 2.0 client used for access the SMD project. It can be found here on the [GPC Credentials Page](https://console.developers.google.com/apis/credentials) | [3.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#step-30---enable-the-sdm-api--get-oauth-client-id) | 
| [Client Secret](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#binding-configuration-parameter-clientid-clientsecret) | **Required:** The Google OAuth 2.0 client secret used for accessing the SDM project. it can be found here on the [GPC Credentials Page](https://console.developers.google.com/apis/credentials)| [3.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#step-30---enable-the-sdm-api--get-oauth-client-id) |
| [Authorization Code (SDM)](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#binding-configuration-parameter-authorizationtoken-refreshtoken) | This is the one time authorization code used to retrieve the refresh and access token used with the SDM API  | [5.2](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#step-52---get-an-access-token) |
| **Optional Pub/Sub** | **The following parameters are only needed if you Enable events using a Pub/Sub subscription** | [6.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-6.0---Subscribe-To-Events#step-60---subscribe-to-events) |
| [Project Id (GPC Project)](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-6.0---Subscribe-To-Events#binding-configuration-parameter-subscriptionid-pubsubprojectid) | Identifies the Google Cloud Platform (GPC) project where the Pub/Sub subscription is created . ex nest-XXXXXXXXXX | [6.1](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-6.0---Subscribe-To-Events#step-61---create-a-pull-subscription) |
| [Subscription Id](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-6.0---Subscribe-To-Events#binding-configuration-parameter-subscriptionid-pubsubprojectid) | Identifies the subscription that is created for subscribing to SDM Pub/Sub events.  This is a name you define to be used when creating the pubsub subscription (ex. NestForHomePubSub)| [6.1](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-6.0---Subscribe-To-Events#step-61---create-a-pull-subscription) |
| [Client ID](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#binding-configuration-parameter-clientid-clientsecret-serviceaccountpath) | Identifies the Google OAuth 2.0 client used for accessing the Pub/Sub subscription.  This can be found here on It can be found here on the [GPC Credentials Page](https://console.developers.google.com/apis/credentials)| [3.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#step-30---enable-the-sdm-api--get-oauth-client-id) |
| [Client Secret](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#binding-configuration-parameter-clientid-clientsecret) | Identifies the Google OAuth 2.0 client secret used for accessing the Pub/Sub subscription.  It can be found here on the [GPC Credentials Page](https://console.developers.google.com/apis/credentials)| [3.0](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#step-30---enable-the-sdm-api--get-oauth-client-id) |
| [Authorization Code (Pub/Sub)](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#binding-configuration-parameter-authorizationtoken-refreshtoken) | This is the one time authorization code used to retrieve the refresh and access token used with the Pub/Sub API| [5.2](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-5.0---Authorize-an-Account#step-52---get-an-access-token) |

## Useful Links ##
| Link | Description |
| :--- | :--- |
| [Device Access Console](https://console.nest.google.com/device-access/project-list) | Nest device access project info (projectId, clientId), device traits documentaion, enable/disable events (pub/sub subscription) |
| [GPC Credentials Page](https://console.developers.google.com/apis/credentials) | Google OAuth 2.0 credentials (clientId, clientSecret) |
| [PCM](https://nestservices.google.com/partnerconnections) | Partner Connections Manager - Allows you to manage which Nest devices are connected to a Device Access project.  This is the same page you initially used to grant access to your Nest devices in Step 5.1  |
| [GPC Dashboard](https://console.cloud.google.com/home/dashboard) | Google Cloud Platform (GPC) - Main dashboard displays the cloud project you created in Step 3.0. This is where you can find the projectId for the nestdeviceaccess.cfg file. |
| [GPC Pub/Sub](https://console.cloud.google.com/cloudpubsub/subscription) | Google Cloud Platform (GPC) - Pub/Sub dashboard displays event message subscriptions for your nest device access project. You can also view messages being queued from events here. |

-------------------------
| [Step 1.0 - Register for Device Access &#10097; &#10097; &#10097;](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-1.0---Register-for-Device-Access#step-10---register-for-device-access) |
| ---: |

