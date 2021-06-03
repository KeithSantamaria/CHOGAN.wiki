# Initial startup info page!

The following page will have all current information on what is needed to get the code on your computer, run the code, and even contribute and add to it!

## Installation
### To actually get the code on your computer you will need the following:

***

* [Git: This links to the installation guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* Some sort of terminal
    Windows
    * The Windows installation of git has the option to install git bash. **Use that** 
    * Windows has powershell by default   
    MacOS and Linux
    * These operating systems should have terminals already installed.
    Other
    * If you are using an OS not mentioned above refer to your OS documentation on to access a terminal and use git

### To later run the program you will need a few other things installed:

***

* We recommend installing an IDE intended for Java to run the backend parts of the project.  [We used IntelliJ community edition. Here is the link to download](https://www.jetbrains.com/idea/download/)
    * You can run all of the java parts via a terminal, but it requires mores steps: [EDIT LATER]

* To run the frontend website, all you really need is some text editor and a terminal, but we recommend using [VSCode](https://code.visualstudio.com/Download) since it has all of that and some other tools.
* We use [MongoDB](https://www.mongodb.com/try/download) to persist our data, so ensure you have that on your system to run it locally. 



***
### To actually get the code on your machine:

Once you have the above tools, on your terminal navigate to the location where you want to store the project and type the following command: 

`git clone https://github.com/KeithSantamaria/CHOGAN.git`

This will create a new directory called "CHOGAN" on your computer with all of the code needed to run the project!

## How to Actually run CHOGAN

So you now have the source code, how do you actually run the program?


## Getting your newly created branch up to date 

## Frontend
For frontend, run NPM install in your terminal of choice in the project directory. Then run NPM start.

## Backend
For backend, run each individual main in ProjectService, UserService, and GatewayService.

### Running Backend in Docker
* Run three separate terminals for each service.

* Run `./gradlew` or `gradle build` or `gradlew.bat` in terminal before trying to build the image(Make sure Docker Daemon is running in the background)

* Then build the docker images via `docker build -t [IMAGE_NAME] .` Be aware of the of the period as the last arg! (Be sure when running the docker build to be in the proper service directory.)

* Then try to run it via `docker run [IMAGE_NAME]`