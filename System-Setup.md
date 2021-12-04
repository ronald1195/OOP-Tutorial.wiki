# System Setup

Software download links:

* [Sourcetree](https://www.sourcetreeapp.com)
* [Visual Studio Code](https://code.visualstudio.com)

## Visual Studio Code

Download the VS Code app from the official source [here.](https://code.visualstudio.com)
Do all the default settings when you are installing the software.

Opening projects and workspaces are simple tasks, but they will still be explained later in this tutorial. 


## GitHub
Create a GitHub account. I won't go into too much detail on how to create a GitHub account since this is very simple but if you want to understand more in-depth how to get started with your repositories read [this guide.](https://guides.github.com/activities/hello-world/)

Once you have your own GitHub account we need to make sure you get a copy of the project.

1. Search for "ronald1195/OOP-Tutorial" from your account. You should be able to find this repository easily. 

![repo search](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/repo%20search.png)

2. Fork the project. This will create a copy of this project into your account and you will be able to work on this copy without altering the original version of the project. 

![fork](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/fork.png)

THAT IS IT! Now you will have a copy of the repo in your account. The changes that you make there are not going to affect the original repository so feel free to go crazy! Test things, break it, fix it, experiment, that is the whole purpose of this tutorial anyway.

## Git

Before you set up Sourcetree it is important that you make sure you can use git. Git is the software that tracks file changes and Sourcetere and other tools like Github desktop uses git and wrap it around a more friendly user interface. 

Follow [this link](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) and follow the steps to install git if necessary. 


## Github Desktop

Although I like the interface that Sourcetree provides sometimes setting it up can be a little challenging depending on the OS you work on or on other account-specific configurations you might need to go through. In case the setup becomes too much of a headache I want to give you another software that would allow you to use git in an easy way. This is Github's own desktop app. 

This is super easy to set up so if you have issues with Sourcetree go ahead and give it a try. Here, follow this link to get the software from their official page: [Github Desktop ](https://desktop.github.com)

## Sourcetree
Download Sourcetree from the official source [here.](https://www.sourcetreeapp.com)

Once the software is downloaded and installed on your computer:

1. Go to Preferences

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/preferences.png) 

2. Go to Accounts and click Add

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/add%20account.png)

3. Sign in to your GitHub account. 

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/sign%20in.png)

Sometimes you might have issues connecting Sourcetree and GitHub so to prevent these you will need to add the SSH key from Sourcetree into your GitHub account. 

4. Copy SSH key into your clipboard.

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/SSH.png)

:warning: 
**Warning
If for some reason you need to create a new SSH key (ex. You are using multiple GitHub accounts on Sourcetree) you want to create a new SSH key holding the ALT button when you are in this window. This will change the 'Copy to clipboard' button to 'Generate key'. Then you can copy this newly created key to your GitHub account.**

5. In your GitHub account go to Settings -> SSH and GPC keys -> New SSH key.

Here name your keys something like "Sourcetree ssh key" or whatever you want and paste the key. Save the key.

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/add%20ssh%20key.png)

6. Add a new remote repository using Sourcetree.

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/clone%20from%20url.png)
![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/clone%20repo.png)

The Repository's URL can be found in the main tab of your repository on GitHub.

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/repo%20url.png)

Once you have done this and name your remote and set a location for it somewhere in your system (I recommend creating a dedicated folder for your GitHub Projects), you should be able to see your new remote on Sourcetree.

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/new%20remote.png)

7. "Checkout" to your working branch. 

Checkout is a Git command. Checkout is used to move from one branch to the other in your working directory. Each branch will contain a version of the code you are working on so working on separate branches allow you to work on separate and different versions of an application. 

You can checkout to different branches using Sourcetree. Right-click in the remote branch you want to work. Click "Checkout.."

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/checkout.png)

You will see that this creates a local branch in your system. You can change the name of the local branch but in this case, it is not necessary. 

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/checkout%20main.png)

You will see the new branch or branches in the "Branches" section of Sourcetree. For this project, you will only need the main branch. If there are other branches these are just to allow the author of this tutorial to work freely on this project while it is not complete and give you access to its finished contents via main. 

8. Verify that you can make changes using Sourcetree ( YOU WILL NEED VS CODE FOR THIS)

One simple way to open this project, once you have created a local copy of it in your local system is to open the "python_workspace.code-workspace" file that is it contains. 

Another way is to open the entire folder where this project is contained. You might need to set up the project to run your Python code if you do it this way. To do this simply install the IntelliSense Python extension available from VS Code.

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/python%20extension.png)

Make any insignificant change in any file of the project. Open any python file in the project (perhaps Lesson1.py). Press enter on an empty line or make any other kind of insignificant change and save the file.

If you go to Sourcetree you will now see that the commit button shows pending changes. 

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/pending%20commits.png)

After reviewing the changes done to the project file, commit your changes by clicking the "commit" button. It is not necessary to add a comment when you commit changes but it is good to start developing the skill of summarizing your changes and adding notes to the commits to make it easier for both you and your team to understand the changes made at specific points of the development cycle.

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/commit%20message.png)

When you are ready, push the local changes you made to the remote repository. Make sure that you are pushing changes to the correct remote branch. If you made changes to main push to main. 

![](https://github.com/ronald1195/OOP-Tutorial/blob/main/Screenshots/push.png)

If your push is successful then you will simply get redirected to the main page in Sourcetree. If any errors are shown then you will need to read the error message and see if there is any indication of what happened. If you get errors at this point it will most likely mean that Sourcetree is not correctly connected to your Github account.  

Feel free to reach out if you can't fix the errors you encounter. 

