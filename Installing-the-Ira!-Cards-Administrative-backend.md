This guide will allow you to copy the files for the backend to your own server, and test that the backend operates functionally. It is not a permanent solution to serve data 24/7, and should be used appropriately to test that the backend is functional.

The ‘backend’ of an app is an administrative tool that makes the data available for apps to fetch. It allows you to edit items and descriptions, add items, and delete them also. It is essentially a way to manage the database that the app uses.

### **Prerequisites:**
* Git Repository – this is where the files for the backend and also the code-base for the app are located. The files for the IRA cards app are located here: [https://github.com/OtagoPolytechnic/LanguageCards.git](https://github.com/OtagoPolytechnic/LanguageCards.git) Alternatively, the backend files can be downloaded directly to the machine.
* A web server that is connected to the internet, and is visible to devices outside its own network. This guide is for deploying to a server that is running an Ubuntu 14.04 Operating System.

### **Preparing the server for code deployment**

Firstly, log in to the machine and ensure that your server is connected to the internet. A quick ping test can ensure full connectivity. Enter the following commands at the prompt, press Ctrl+C to stop the test:

`ping www.google.com`

A successful test should look similar to this, no need to worry about the numbers, this is just an indication of the connection strength.

![Ping Test Example Output](https://github.com/OtagoPolytechnic/LanguageCards/blob/master/Wiki Images/ping_test_output.png)

Now that we’re connected, we can download and install updates to the machine. This ensures that the machine is operating with the most current versions of software that we’ll use to deploy the code. Run the following commands:

`sudo apt-get update`

You may be asked to enter your login details again, this is the system checking that you have the proper authorisation to run the updates. Accept any warnings regarding disk space.

After the packages have been updated (this may take a few minutes, depending on connection speed and updates to be installed), we can begin installing the tools we need to deploy the backend. We will use a similar command as last time, apart from this time we specify which package to download and install. This is the same as fetching an app off the App Store.

```
sudo apt-get install python
sudo apt-get install python-pip
sudo apt-get install subversion
```

It’s important to check that pip is installed successfully, so a quick command that displays the version of pip installed will confirm a clean install.

`pip -V`

After a successful install of these packages, we can use pip to install more packages that are more specific and integral to running our backend. 

```
sudo pip install django
sudo pip install djangorestframework
```

### **Downloading files from GitHub**

After all the packages are installed properly, we can shift our focus to downloading the files from the GitHub repository. Run the following command to download the admin folder directly to your machine.

`sudo svn checkout https://github.com/OtagoPolytechnic/LanguageCards/trunk/admin`

You might not see any activity immediately because GitHub takes up to 30 seconds to convert the files for download.

A successful download can be checked with the following commands:

```
ls
cd admin
ls
```

You could expect the output to look similar to this. This verifies that all the files were downloaded successfully.

![List Directory Example Output](https://github.com/OtagoPolytechnic/LanguageCards/blob/master/Wiki Images/ls_output.png)

### **Testing the server is operational**

With the files properly downloaded, we can test that they are properly configured. You will need to know your server’s IP address. 

`sudo python manage.py runserver ip_address:8000`

![Run Server Example Output](https://github.com/OtagoPolytechnic/LanguageCards/blob/master/Wiki Images/runserver_output.png)

Verify that the server is running by using another computer. Open a web browser such as Google Chrome, Safari, or Internet Explorer, and enter the address of your server.

Eg http://10.25.1.59:8000/admin

You should be greeted with the Django admin page!

![Django Admin Welcome Page](https://github.com/OtagoPolytechnic/LanguageCards/blob/master/Wiki Images/admin_welcome.png)

### **Using the admin interface to manage Word Records**

The Django interface is an extremely powerful tool to help manage your information. From here you can view all the database records, add and remove them, and even edit existing items.

http://ip_address:8000/admin

To use the admin interface we’ll need an administrative account. We can make those through the server, and you can create as many as you wish. Think about who will be maintaining the data, or you may wish to create just one user that multiple people can use. 

Head to the server console window. To add a superuser account for admin access, we’ll need to stop running the test server temporarily. Press Ctrl+C to stop the server.

Next run the following commands to add a superuser, and enter the new credentials when prompted.

`sudo python manage.py createsuperuser`

Enter your desired username and press enter. 
You will then be prompted for your desired email address.
The final step is to enter your password. You will be asked to enter your password twice, the second time as a confirmation of the first.

![Create SuperUser Example Output](https://github.com/OtagoPolytechnic/LanguageCards/blob/master/Wiki Images/createsuperuser.png)

Execute the same command as previous to temporarily run the server.

`sudo python manage.py runserver ip_address:8000`

### **Using the Admin Interface**

Reload the admin page, and enter your credentials as created in the previous step.

![Admin Home](https://github.com/OtagoPolytechnic/LanguageCards/blob/master/Wiki Images/admin_welcome.png)

From here you can view and edit Users and Groups. By clicking on Users you can see a list of Users currently in the system. Feel free to remove or add any as you see fit.

![View Users](https://github.com/OtagoPolytechnic/LanguageCards/blob/master/Wiki Images/view_users.png)

If you wanted to add accounts that staff can use to manage the data you can click the “Add” button next to Users, and follow the prompts.

![Add User](https://github.com/OtagoPolytechnic/LanguageCards/blob/master/Wiki Images/add_user.png)

### **Viewing Word Records**

More importantly the admin interface allows you to view Word Records and their translations. These are the direct translations that show up in the mobile app. 

You can view the existing Words by clicking on “Word records”.

![Admin Home Page](https://github.com/OtagoPolytechnic/LanguageCards/blob/master/Wiki Images/admin_homepage.png)

![View Word Records](https://github.com/OtagoPolytechnic/LanguageCards/blob/master/Wiki Images/view_word_records_all.png)

From here it is possible to search for a particular word using the Search Bar at the top of the Results Page.

You can also filter words depending on their language.

![View Words per Language](https://github.com/OtagoPolytechnic/LanguageCards/blob/master/Wiki Images/view_word_records_maori.png)

### **Editing Word Records**

By clicking the “Add Word Record” button, you can create new words and their translations. You can also select if the word is ‘published’ or not. This determines whether the word will be shown on the app.