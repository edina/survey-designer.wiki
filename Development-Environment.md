This guide outlines the setting up of the Survey Designer development environment.

### Prepare npm environment

Note: using nvm is recommended as a convenient tool to switch between npm versions.

```
$ sudo apt-get update
$ sudo apt-get -y install build-essential libssl-dev curl git libfontconfig
$ curl https://raw.githubusercontent.com/creationix/nvm/v0.25.0/install.sh | bash
```

Logout/login user for the environment for the npm environment to be configured. Node v4.0 is recommended which is compatible with ES6:

```
$ nvm install 4.0
$ nvm alias default v4.0
```

### Clone the SD repo and install all the libs

```
$ git clone git@github.com:edina/survey-designer.git
$ cd survey-designer
$ npm install jspm@0.16.42
$ npm install && jspm install
```

### SD Configuration

The SD configuration already exists in config/env.json

```
{
    "development": {
        "PCAPI": {
            "baseurl": "http://localhost:8080",
            "userid": "00000000-0000-0000-0000-000000000000",
            "version": ""
        },
        "fields": [
            "text",
            "range",
            "textarea",
            "checkbox",
            "radio",
            "select",
            "image",
            "audio",
            "warning",
            "dtree"
        ]
    },
    "production": {
        "PCAPI": {
            "baseurl": "",
            "userid": "00000000-0000-0000-0000-000000000000",
            "version": "1.3"
        },
        "fields": [
            "text",
            "range",
            "textarea",
            "checkbox",
            "radio",
            "select",
            "image",
            "audio",
            "warning",
            "dtree"
        ]
    }
}
```

The fields that need to be filled in are:
* **baseurl**: which is the domain that pcapi is served
* **version**: is the version number of the pcapi, it can be empty string, in this case the url won't have the version number and the pcapi keyword
* **userid**: is the uuid of the logged in users. In case of COBWEB the uuid is the same and the authentication system is the one responsible to store the data on the right place.
* **fields**: are the fields that SD can generate. gps and help have not been implemented yet.

### Alternative Installation with Docker

The Survey Designer can be deployed using Docker:

```
docker build -t survey-designer https://raw.githubusercontent.com/edina/survey-designer/master/docker/Dockerfile
docker run -d -p 80:80 survey-designer /usr/sbin/apache2ctl -D FOREGROUND
```

By default the Survey Designer connects to a PCAPI at 0.0.0.0:8080, to connect to different PCAPI use the build-arg `pcapi_host`, e.g:

```
docker build -t survey-designer --build-arg pcapi_host="myhost:1111\/pcapi"  https://raw.githubusercontent.com/edina/survey-designer/master/docker/Dockerfile
```

### Install PCAPI

An instance of [PCAPI](https://github.com/cobweb-eu/pcapi) needs to be installed in order to be used by the dev environment. If you run a development version of the PCAPI then your development configuration file is ready. If you want to run a PCAPI instance behind apache then you need to replace the baseUrl of the configuration file to be the new one.

### Run Server

Final step is to run the server and check the application on the browser.

```
$ npm run serveit
```

This script is updating the .env to be in development mode. The application can be accessed by this url [http://localhost:8080/#survey-designer](http://localhost:8080/#survey-designer)

