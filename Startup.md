# Initial startup info page!

## Installation
Download REPO from Github to desired folder.

## Frontend
For frontend, run NPM install in your terminal of choice in the project directory. Then run NPM start.

## Backend
For backend, run each individual main in ProjectService, UserService, and GatewayService.

### Running Backend in Docker
* Run three separate terminals for each service.

* Run `./gradlew` or `gradle build` or `gradlew.bat` in terminal before trying to build the image(Make sure Docker Daemon is running in the background)

* Then build the docker images via `docker build -t [IMAGE_NAME] .` Be aware of the of the period as the last arg! (Be sure when running the docker build to be in the proper service directory.)

* Then try to run it via `docker run [IMAGE_NAME]`