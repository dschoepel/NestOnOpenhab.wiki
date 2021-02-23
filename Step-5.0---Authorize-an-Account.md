## Step 5.0 - Authorize an Account ##

With your Google Cloud Platform (GCP) and Device Access projects created, the next steps walk you through Google account authorization of your supported Google Nest devices for the Smart Device Management (SDM) API.

>**NOTE:** The following steps will require you to enter Curl commands from a command line interface on your system.  
> - These work best if you can use a Linux system command line interface. Typically you would ssh into your system to execute command on the command line interface (CLI).
> - If you need to use a Windows PC, you can try these from the command line, but for https you will need to enclose the URL in double quotes (") rather than single quotes (').  I have not had success with this, so try at your own risk.
> - On Windows/MAC you could also install git which has a command line interface (bash) where you can run the commands.  Here is one link to instructions to [Install Git](https://github.com/git-guides/install-git).  I have had success with this approach.

### Step 5.1 - Link your account ###

To view structures and devices, you must link a Google account to your Device Access project using the Partner Connections Manager (PCM). PCM allows the user to grant permission to allow developers to access their structures and device data.

