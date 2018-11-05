Welcome to the Fetchr wiki!

# 	Node Js and npm

   *  For the network application we chose to use NodeJS2 because it comes with a lot of free packages and comes with 
        npm which makes it easy for JavaScript developers to share and reuse code and makes it easy to update the code 
        that you’re sharing, so you can build amazing things.

   ###   	Download for Windows
      i.	Nodejs can be installed following these steps
         •	Go to the browser https://nodejs.org/en/download/
         •	For windows, run the Nodej.js.msi and follow the steps needed to install
            * 	To verify the installation run node -v in your terminal once the installation is done
            *   To update the version of npm run npm install npm --global
      ii.	Install npm
            •	npm is installed and is distributed with Node.js- which means that when you download Node.js,
                you automatically get npm installed on your computer.
   ###  	Download for Mac
      i.	Before you can install Node, you’ll need to have two other applications, Xcode and Homebrew.
                once you’ve got these on your machine, installing Node takes just a few minutes 
         •	XCode 
            *     Is a development software is used to build Mac and iOS apps, but it also includes the tools you
                 need to compile software for use on your Mac. XCode is free and you can find it in the Apple App Store.
            * 	. https://developer.apple.com/xcode/downloads/

         •	Homebrew
            * 	 a package manager for the Mac that makes installing most open source sofware (like Node) 
                 as simple as writing brew install node
            * 	To install Homebrew just open Terminal and type ruby 
                o  -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
                   You’ll see messages in the Terminal explaining what you need to do to complete the installation
                   process

# 	Install My SQL 
   ### 	For Windows
      i.	Use the following link https://www.mysql.com/downloads/
      ii.	The most important ones that are necessary are MySQL servers and workbench, but it wouldn’t hurt to get
                the full product

   ### 	For Mac
      i.	Use the following link
   https://geeksww.com/tutorials/database_management_systems/mysql/installation/how_to_download_and_install_mysql_on_mac_os_
x.php 
         •	Download MySQL for OS X
         •	Unpack downloaded .dmg file
         •	Install MySQL from downloaded file
         •	Install and setup auto start package for MySQL on OS X
         •	Connect to installed MySQL server
         	
3.	Install Git
   a.	From browser
      i.	https://git-scm.com/downloads 
   b.	From terminal
      i.	https://git-scm.com/book/en/v2/Getting-Started-Installing-Git 
      ii.	https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository 

4.	Once you get git installed, set up, ready and running for the project, you need to clone the project from git.
   a.	Using a terminal you need to run the following command git 
        $ git clone https://github.com/Dsafanyuk/Fetchr.git
	
5.	To run the API you run the following commands
   a.	cd fetcher
   b.	cd api
   c.	npm install 
   d.	node app.js
	
