_This tutorial will guide you through how to set up the development environment so that you can begin contributing to the project._

This guide will assume that you are using windows and eclipse, but if you are using another IDE or OS there should be guides elsewhere which can assist you in setting up the project.

### Simple Guide
1. Fork the repo
2. Clone your fork
3. Import a new gradle project

## Step 1 - Forking
The first step is to create your own fork of the project, to do this navigate to the [main repository](https://github.com/Vezaria/DungeonsOfNantgarth) and click the fork button in the upper right corner.

![](https://i.imgur.com/qr5OSW2.png)

Now you should have your own repository which is a direct copy of the main repository.

![](https://i.imgur.com/nIzydne.png)

## Step 2 - Cloning
Next you should download and sign in to the [GitHub desktop application](https://desktop.github.com/). After you sign in you need to click the button which says "Clone a repository".

![](https://i.imgur.com/7wjQUAu.png)

This should open a dialog with a list of all of your repositories, provided you logged into your GitHub account on the application.
Select your fork of the project and hit "Clone". For this example I am going to clone it into my C drive.

![](https://i.imgur.com/BenAQ9Z.png)

Now the project will download into the folder which you specified.

![](https://i.imgur.com/iHshGF2.png)

## Step 3 - Importing the project

Next, open up Eclipse and set the workspace to the folder which you cloned.

![](https://i.imgur.com/6hYcA5f.png)

Once Eclipse loads, right click in the project explorer and click "Import" then "Gradle Project".

![](https://i.imgur.com/tsphzIG.png) 
![](https://i.imgur.com/N36owMO.png)

Hit next until you you prompted to input a root directory. Set the root directory to the "nantgarth-client" folder in the root of your clone.

![](https://i.imgur.com/V9yZFqt.png)

Hit the next button a few times until you can press finish, eclipse may then have to download some stuff but after it is finished you should have the project layout as seen below.

![](https://i.imgur.com/dJESjlh.png)

## Step 4 - Code
Now you are ready to begin making your own changes to the codebase.