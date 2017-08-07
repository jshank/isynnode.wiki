# isynnode docker-compose
Dockerized version of the [isynnode solution](https://github.com/exking/isynnode) by @exking for integrating the Nest Thermostat API into the
Universal Devices ISY platform.

## Prerequisites
- Docker
- Docker Compose
- git

## Setup process
1. Clone jshank/isynnode repository `git clone https://github.com/jshank/isynnode.git`
2. `cd nodeapp`
3. `cp config.json.sample config.json`
4. `cp nestapi.json.sample config.json`
5. Setup a [Nest developer account](https://developers.nest.com/) to get Nest API credentials
6. [Create a product](https://codelabs.developers.google.com/codelabs/wwn-api-quickstart/#2) and capture OAuth Product ID and Product Secret
7. Edit nestapi.json and add your credentials
9. Run `docker-compose up -d`
11. In your browser, access `http://<docker host ip>:8881`
12. Click on the link to obtain a PIN code, authorize the app and then copy the resulting key into the text box on the page
13. You now have a list of REST methods for controlling your Nest thermostat from ISY

## Propogating Nest data into the ISY *Optional*
1. If you have multiple thermostats, make note of which number corresponds to which thermostat at the top of the page
2. Create state variables in the UD Admin Console for each of the fields you want to capture (temp, humidity, etc). Reference the config.json file for names.
3. Edit config.json and setup the variables to match your UD Admin Console:
![screen shots of config.json and UD admin console](https://github.com/jshank/isynnode/raw/master/isynnode%20variables.png)
4. At the bottom of config.json, enter the credentials for your isy
5. Copy the modified config.json file into the docker container `docker cp nodeapp/config.json isynest_isynest_1:/usr/src/app/config.json`
6. Reload the configuration file by going to`http://<docker host ip>:8881/reconfig`
7. Within a few minutes you should see the temperature and any other variables you setup in the config.json file show up under the Variables section in the Universal Devices Admin Console