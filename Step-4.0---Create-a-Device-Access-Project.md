## Step 4.0 - Create a Device Access Project

Return to the Device Access Console.

1. At the Console home screen, select **&oplus; Create project**.
2. Fill out each screen in the creation process:

| Screen | Instructions |
| ------ | ------------ |
| ![Project Name](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-project-step-01.png) | 1. Enter a name for your project.  This can be any name you would like to use to describe the project.  Press next once you have entered your project name... |
| ![OAuth ID](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-project-step-02.png) | 2. Enter the OAuth 2.0 Client ID generated during Set up Google Cloud Platform. If you didn't copy your OAuth Client ID earlier, you can find it in the credentials.json file you downloaded. Don't skip this step.  One you have copied and pasted your ID, click next to enable events...|
| ![Enable Events](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-project-step-03.png) | 3. Enable or disable events. Events are managed by Google Cloud Pub/Sub and provide asynchronous updates for all devices and structures authorized for your project. Select Enable if you want events. If you're not sure, select Disable. They can always be enabled later. |
