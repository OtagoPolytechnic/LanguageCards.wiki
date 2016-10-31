This guide will allow you to copy the files for the backend to your own server, and test that the backend operates functionally. It is not a permanent solution to serve data 24/7, and should be used appropriately to test that the backend is functional.

The ‘backend’ of an app is an administrative tool that makes the data available for apps to fetch. It allows you to edit items and descriptions, add items, and delete them also. It is essentially a way to manage the database that the app uses.

**Prerequisites:**
* Git Repository – this is where the files for the backend and also the code-base for the app are located. The files for the IRA cards app are located here: [https://github.com/OtagoPolytechnic/LanguageCards.git](https://github.com/OtagoPolytechnic/LanguageCards.git) Alternatively, the backend files can be downloaded directly to the machine.
* A web server that is connected to the internet, and is visible to devices outside its own network. This guide is for deploying to a server that is running an Ubuntu 14.04 Operating System.

**Preparing the server for code deployment**

Firstly, log in to the machine and ensure that your server is connected to the internet. A quick ping test can ensure full connectivity. Enter the following commands at the prompt, press Ctrl+C to stop the test:

`ping www.google.com`

A successful test should look similar to this, no need to worry about the numbers, this is just an indication of the connection strength.

![Ping Test Example Output](https://github.com/OtagoPolytechnic/LanguageCards/blob/master/ping_test_output.png)

Now that we’re connected, we can download and install updates to the machine. This ensures that the machine is operating with the most current versions of software that we’ll use to deploy the code. Run the following commands:

`sudo apt-get update`

You may be asked to enter your login details again, this is the system checking that you have the proper authorisation to run the updates. Accept any warnings regarding disk space.

After the packages have been updated (this may take a few minutes, depending on connection speed and updates to be installed), we can begin installing the tools we need to deploy the backend. We will use a similar command as last time, apart from this time we specify which package to download and install. This is the same as fetching an app off the App Store.

```sudo apt-get install python
sudo apt-get install python-pip
sudo apt-get install subversion
```

It’s important to check that pip is installed successfully, so a quick command that displays the version of pip installed will confirm a clean install.

`pip -V`

After a successful install of these packages, we can use pip to install more packages that are more specific and integral to running our backend. 

```sudo pip install django
sudo pip install djangorestframework
```

**Downloading files from GitHub**

After all the packages are installed properly, we can shift our focus to downloading the files from the GitHub repository. Run the following command to download the admin folder directly to your machine.

`sudo svn checkout https://github.com/OtagoPolytechnic/LanguageCards/trunk/admin`

You might not see any activity immediately because GitHub takes up to 30 seconds to convert the files for download.

A successful download can be checked with the following commands:

```
ls
cd admin
ls
```