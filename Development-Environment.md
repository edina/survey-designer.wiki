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

### Create SD Configuration

```
$ cp cfg.js.example cfg.js
```

An example of the structure is:

```
var cfg = {
        "baseurl": "<pcapi domain>",
        "pcapianonymous": "<anon user id",
        "userid": "00000000-0000-0000-0000-000000000000",
        "version": "<version>",
        "options": [
            "text",
            "range",
            "textarea",
            "checkbox",
            "radio",
            "select",
            "image",
            "audio",
            "warning",
            "gps",
            "help",
            "dtree"
        ]
};
```

The fields that need to be filled in are:
* **baseurl**: which is the domain that pcapi is served
* **pcapianonymous**: is COBWEB specific and is the unique id of the public user
* **version**: is the version number of the pcapi, it can be empty string, in this case the url won't have the version number and the pcapi keyword
* **userid**: is the uuid of the logged in users. In case of COBWEB the uuid is the same and the authentication system is the one responsible to store the data on the right place.
* **options**: are the fields that SD can generate. gps and help have not been implemented yet.

### Run Server

Final step is to run the server and check the application on the browser.

```
$ http-server
```

The application can be accessed by this url [http://localhost:8080/#survey-designer](http://localhost:8080/#survey-designer)

### Run Unit Tests

For running tests you need to make sure that jspm mode is remote. 

```
$ jspm setmode remote
```
For some unknown reason phantomjs cannot pick up the local libs for running the tests. They need to be added as cdn libs. The command for running the tests is:

```
$ npm run test
```

