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

### Global npm prerequisites

A few libraries are needed to be installed on npm globally

```
$ npm -g install jspm phantomjs http-server
```

* [jspm] (http://jspm.io/): is a package manager, needed for installing all the es6 libraries
* [phantomjs] (http://phantomjs.org/): is a headless WebKit scriptable with a JavaScript API.
* [http-server] (https://www.npmjs.com/package/http-server): is a simple, zero-configuration command-line http server.


### Clone the SD repo and install all the libs

```
$ git clone git@github.com:edina/survey-designer.git
$ cd survey-designer
$ npm install
$ jspm install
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

What needs to be added is a .env file inside config directory that will define if the app should be served on dev or production level:
```
development
```

### Install PCAPI

An instance of [PCAPI](https://github.com/cobweb-eu/pcapi) needs to be installed in order to be used by the dev environment. If you run a development version of the PCAPI then your development configuration file is ready. If you want to run a PCAPI instance behind apache then you need to replace the baseUrl of the configuration file to be the new one.

### Run Server

Final step is to run the server and check the application on the browser.

```
$ http-server
```

The application can be accessed by this url [http://localhost:8080/#survey-designer](http://localhost:8080/#survey-designer)

