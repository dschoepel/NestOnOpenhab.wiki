## Step 4.0 - Create a Device Access Project

Return to the Device Access Console.

1. At the Console home screen, select **&oplus; Create project**.
2. Fill out each screen in the creation process:

| Screen 	| Instructions 	|
|-	|-	|
| ![Project Name](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-project-step-01.png) 	| 1. Enter a name for your project. <br>   - This can be any name you would like to use to describe the project.  <br>   Press next once you have entered your project name... 	|
| ![OAuth ID](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-project-step-02.png) 	| 2. Enter the OAuth 2.0 Client ID.  <br>  This was generated when you were setting up your Google Cloud Platform in [Step 3.6](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#step-30---enable-the-sdm-api--get-oauth-client-id). <br>   If you didn't copy your OAuth Client ID earlier, you can find it in the credentials.json file you downloaded. <br>   Your ID should have a series of numbers and letters ending with _.app.googleusercontent.com_ <br>   **Don't** skip this step. <br>   Once you have copied and pasted your ID, click next to enable events... 	|
| ![Enable Events](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-project-step-03.png) 	| 3. Click the Enable events button. <br>   Events are managed by Google Cloud Pub/Sub (subscription).  <br>   This provides for asynchronous updates of all devices and structures authorized for your project. <br>   They can always be disabled later from the Device Access Console. 	|
