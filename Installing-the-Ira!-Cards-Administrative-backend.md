This guide will allow you to copy the files for the backend to your own server, and test that the backend operates functionally. It is not a permanent solution to serve data 24/7, and should be used appropriately to test that the backend is functional.

The ‘backend’ of an app is an administrative tool that makes the data available for apps to fetch. It allows you to edit items and descriptions, add items, and delete them also. It is essentially a way to manage the database that the app uses.

**Prerequisites:**
* Git Repository – this is where the files for the backend and also the code-base for the app are located. The files for the IRA cards app are located here: [https://github.com/OtagoPolytechnic/LanguageCards.git](https://github.com/OtagoPolytechnic/LanguageCards.git) Alternatively, the backend files can be downloaded directly to the machine.
* A web server that is connected to the internet, and is visible to devices outside its own network. This guide is for deploying to a server that is running an Ubuntu 14.04 Operating System.

**Preparing the server for code deployment**

Firstly, log in to the machine and ensure that your server is connected to the internet. A quick ping test can ensure full connectivity. Enter the following commands at the prompt, press Ctrl+C to stop the test:

`ping www.google.com`

A successful test should look similar to this, no need to worry about the numbers, this is just an indication of the connection strength.

