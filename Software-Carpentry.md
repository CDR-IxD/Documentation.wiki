# IxD Group Software Carpentry
<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [IxD Group Software Carpentry](#ixd-group-software-carpentry)
	- [Introduction](#introduction)
	- [Text Editors and IDEs](#text-editors-and-ides)
		- [Text Editors](#text-editors)
			- [Atom](#atom)
			- [Notepad++](#notepad)
			- [Sublime Text](#sublime-text)
		- [Integrated Developer Environments](#integrated-developer-environments)
			- [RStudio - R](#rstudio-r)
			- [Rodeo - Python](#rodeo-python)
			- [Arduino](#arduino)
			- [Processing](#processing)
	- [Lab wide file storage](#lab-wide-file-storage)
		- [ClifNAS - Network Attached storage](#clifnas-network-attached-storage)
		- [Connecting to the NAS](#connecting-to-the-nas)
	- [Version Control](#version-control)
		- [Git](#git)
			- [GitHub](#github)
			- [Bitbucket](#bitbucket)
		- [Git GUI’s - Sourcetree](#git-guis-sourcetree)
	- [Self contained projects in R, NodeJS, Python](#self-contained-projects-in-r-nodejs-python)
		- [Revolution R](#revolution-r)
		- [NodeJS](#nodejs)
		- [Python virtualenv](#python-virtualenv)
	- [Source code style & commenting best practices](#source-code-style-commenting-best-practices)
		- [Style guides](#style-guides)
			- [Python Style](#python-style)
			- [R Style](#r-style)
			- [Javascript Style](#javascript-style)
			- [HTML/CSS Style](#htmlcss-style)
			- [C++/Arduino Style](#carduino-style)
		- [Commenting your code](#commenting-your-code)
	- [Unix shell navigation](#unix-shell-navigation)
	- [Computer Backup](#computer-backup)
		- [Local backup](#local-backup)
		- [Cloud Backup](#cloud-backup)
		- [File services](#file-services)

<!-- /TOC -->
## Introduction
In this guide, we will go over some things to make developing software for research a little easier. This is not a guide about programming, but rather, is a guide about system setup and infrastructure to help make programming and computing within our lab a little easier.

## Text Editors and IDEs
While it seems a little simple, a good text editor can really help you while you write software. With features such as text highlighting and code completion, a good environment to write software in can make writing code faster and easier. For specific types of programming, IDEs can help by giving you a lot of powerful features that are designed for the type of work you are doing, such a building apps, analyzing data, or developing microcontroller code. In this section, we will go over some great, free options in each category.

### Text Editors
#### Atom
The Atom text editor is a very full featured editor with a huge number of add-ons to make it even more powerful. This is Nik's main editor as is free, cross platform, and has very easy ways to enhance the software through packages. Some of the features that are really nice include SFTP access through a free package, lots of themes, a view for projects in the sidebar, and support for almost any language. However, the editor can be a little heavy and sometime slow in some rare instances. Atom can also show you when things are not committed to your git repo.

Cross-platform download: https://atom.io

#### Notepad++
On Windows, Notepad++ is a great text editor. Not as fully featured as Atom, but great syntax highlighting and theme setting. Also fast and stable.

Windows download: https://notepad-plus-plus.org/download/

#### Sublime Text
Sublime Text is a great editor developed for Mac. Like, Notepad++, it is fast and stable, but like Atom has a lot of packages to help enhance the editor for code development. While great, Sublime is free to try forever. If you don't pay you get a popup every so often asking for support, which can be a little annoying. Also, there are not as many packages as in the Atom editor.

Mac download: http://www.sublimetext.com/2

### Integrated Developer Environments
#### RStudio - R
RStudio is the de facto standard IDE for writing R statistics code. Tailor made for R, the IDE has great syntax highlighting, code completion, data viewing, and package management. In addition it has a great feature called R Markdown, which allows you to embed R code into a markdown document that easily export to HTML, PDF, and Word. This lets you write well formatted notes describing the analysis you are doing. A great IDE for R if you like using a development environment like MATLAB.

Cross-platform: https://www.rstudio.com/products/rstudio/download/

#### Rodeo - Python
For Python data analysis, Rodeo is a nice IDE, similar to RStudio and MATLAB. Great for working with data and plots.

Cross-platform: https://www.yhat.com/products/rodeo/downloads

#### Arduino
For writing Arduino code, the Arduino IDE is the standard. Lot's of nice mew features in the newest version. One thing to be careful with is that new versions can break old code. Often time, you will need a few versions if you are running old code (1.6.7, 1.0.5, 0.99) but if you are writing new code, start with the newest IDE.

Cross-platform: https://www.arduino.cc/en/Main/Software

#### Processing
Processing is a great language for interactive screen graphics. The newest Processing IDE has a lot of nice new features. If you haven't upgraded yet, try it out. One thing to note is that there are some compatibility issues between Processing 2 and 3, so you may need both versions to run older and new code.

Cross-platform: https://processing.org/download/

## Lab wide file storage
### ClifNAS - Network Attached storage
### Connecting to the NAS

## Version Control
Version control allows you to save snapshots of your code as you work on it. This is great for when you have an idea, make changes and then break everything. You can just revert back to the state when you last had working code. One thing to note, is that you are only as good as your last commit. A good rule is to commit often.

With version control, you save the snapshots on a remote server. This means you can easily share your code, but also that you have a backup off your computer in case anything goes wrong on your local machine.

### Git
Within our lab, we have settled on using Git for version control. Although a bit complicated, there are 4 main concepts you need to know:

1. Fetch - Get the status of the remote server, see if you need to update your local copy of the code.

2. Pull - Download the new changes to the code from the remote server.

3. Commit - Save a snapshot of your code locally on your machine.

4. Push - Save a snapshot of all your changes to the code on the remote server.

For remote servers to store and share your code you can use GitHub or Bitbucket. These are online, managed services. They have nice features like issue tracking, wikis (like this one), and code sharing.

#### GitHub
GitHub is the most popular. Accounts are free and you can get a few private accounts where only you and your collaborators can see your code. This is really good for sharing open source code that anyone online can use. They have really nice features to manage your code and provide and easy online interface.

#### Bitbucket
Similar to Github, but with education accounts you can get more private repos. We use both and might use either for projects.

### Git GUI’s - Sourcetree
Git can be used using the command line in your terminal, but this can be a pain. Instead, I like to use a graphical interface for Git. Sourcetree is a nice interface from Atlassian [https://www.sourcetreeapp.com]

This tool allows you to see you repo and present the changes you have made.

## Self contained projects in R, NodeJS, Python

### Revolution R

### NodeJS

### Python virtualenv


## Source code style & commenting best practices

Style and commenting in your code is more important than you would think. When you are writing some code, even a simple analysis script, having good style and comment will allow you to understand your code later and will make your code more readable for others in the group.

### Style guides
You can find style guides online for different languages. You do not need to hold these a very strict rules, but usign some consistent style will make your code easier to read and easier for others to parse when looking for variables and functions. The google style guides are online and reasonable starters:

#### Python Style
https://google.github.io/styleguide/pyguide.html

#### R Style
https://google.github.io/styleguide/Rguide.xml

#### Javascript Style
https://github.com/airbnb/javascript

#### HTML/CSS Style
http://google.github.io/styleguide/htmlcssguide.xml

#### C++/Arduino Style
https://google.github.io/styleguide/cppguide.html

### Commenting your code
http://improvingsoftware.com/2011/06/27/5-best-practices-for-commenting-your-code/


## Unix shell navigation

## Computer Backup

You need a backup system. No questions. People have lost their entire theses because of spilled coffee on a laptop. Seriously.

A good system includes both local and offsite backup. I recommend both, but offsite does bring up privacy issues.

### Local backup
Get yourself an external USB 3 hard drive and setup back on your computer. Just use the built in backup feature of your OS (Time Machine on Mac is great, On Windows the hard drive often come with nice software.)

Here are options for a few drives:

1TB: http://amzn.com/B00W8XXRPM

2TB: http://amzn.com/B00DULWSXI

4TB: http://amzn.com/B00E3RH61W

I use Western Digital, Lacie, and HGST and prefer them over Seagate usually.

### Cloud Backup

I use Backblaze (https://www.backblaze.com) and it is what we use in the lab. Getting data back can be a pain, but it is cheap ($5/month).

Carbonite: http://www.carbonite.com

### File services
You should also use Dropbox or Box for your documents or work. Stanford has 50GB box accounts and is behind Stanford firewalls if you care about those things.
