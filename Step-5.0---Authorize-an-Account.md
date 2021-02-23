## Step 5.0 - Authorize an Account ##

With your Google Cloud Platform (GCP) and Device Access projects created, the next steps walk you through Google account authorization of your supported Google Nest devices for the Smart Device Management (SDM) API.

### Step 5.1 - Link your account ###

To view structures and devices, you must link a Google account to your Device Access project using the Partner Connections Manager (PCM). PCM allows the user to grant permission to allow developers to access their structures and device data.

This step will utilize your _web browser_ to generate an authorization code for your Nest devices.  

The code will be used in Step 5.2 to generate an access and refresh token needed to authorize the SDM API to retrieve status/events and change settings on your Nest devices.

For this step you will need your **projectId** and your OAuth **clientId** to build a URL that you will paste into your web browser.  

Google has made it a bit easier to build this URL on the Quick Start Guide page for [Authorizing an Account](https://developers.google.com/nest/device-access/authorize) (use this link to go to the page where they have provided a code block, paste your **projectId** and **clientId** into the URL where you see the red prompts, then copy the URL so it can be pasted into your web browsers address bar).

**URL code block:**

    https://nestservices.google.com/partnerconnections/project-id/auth?
    redirect_uri=https://www.google.com&
    access_type=offline&
    prompt=consent&
    client_id=oauth2-client-id&
    response_type=code&
    scope=https://www.googleapis.com/auth/sdm.service

After pasting the URL into your web browsers address bar, hit Enter to begin the account linking process outlined on the "Link your account" section of the Quick Start Guide -> [Authorize an Account](https://developers.google.com/nest/device-access/authorize) page. 

The instructions are very clear what you need to do, your goal is to get to step 6 and capture the Authorization Code that they send back in the URL of the address bar.

---------------------------
>**NOTE:** The following steps will require you to enter Curl commands from a command line interface on your system.  
> - These work best if you can use a Linux based operating system. Typically, if you don't have console access, you would SSH into your system to execute commands on the command line interface (CLI).
> - If you need to use a Windows PC, you can try these from the command line, but for https you will need to enclose the URL in double quotes (") rather than single quotes (').  I have not had success with this, so try at your own risk.
> - On Windows/MAC you could also install git which has a command line interface (bash) where you can run the commands.  Here is one link to instructions to [Install Git](https://github.com/git-guides/install-git).  I have had success with this approach.
--------------------------------

### Step 5.2 - Get an access token ###
In this step we will use the authorization code to retrieve an access token, that you can use to call the SDM API.




