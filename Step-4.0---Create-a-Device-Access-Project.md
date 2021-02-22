## Step 4.0 - Create a Device Access Project

Return to the Device Access Console.

1. At the Console home screen, select **&oplus; Create project**.
2. Fill out each screen in the creation process:

| Screen 	| Instructions 	|
|-	|-	|
| ![Project Name](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-project-step-01.png) 	| 1. Enter a name for your project. <br>    &#9726; This can be any name you would like to use to describe the project.  <br> <br>  &#9726;  Press next once you have entered your project name... 	|
| ![OAuth ID](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-project-step-02.png) 	| 2. Enter the OAuth 2.0 Client ID.  <br>   &#9726; This was generated when you were setting up your Google Cloud Platform in [Step 3.6](https://github.com/dschoepel/NestOnOpenhab/wiki/Step-3.0---Enable-the-SDM-API-&-Get-OAuth-Client-ID#step-30---enable-the-sdm-api--get-oauth-client-id). <br> <br>  &#9726;  If you didn't copy your OAuth Client ID earlier, you can find it in the credentials.json file you downloaded. <br> <br>  &#9726;  Your ID should have a series of numbers and letters ending with _.app.googleusercontent.com_ <br> <br>  &#9726;  **Don't** skip this step. <br> <br>  &#9726;  Once you have copied and pasted your ID, click next to enable events... 	|
| ![Enable Events](https://github.com/dschoepel/NestOnOpenhab/blob/main/doc/create-project-step-03.png) 	| 3. Click the Enable events button. <br> <br>  &#9726;  Events are managed by Google Cloud Pub/Sub (subscription).  <br> <br>   &#9726; This provides for asynchronous updates of all devices and structures authorized for your project. <br> <br>  &#9726;  They can always be disabled later from the Device Access Console. |
