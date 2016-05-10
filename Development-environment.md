This guide is responsible of getting you through the dev environment of survey designer.

## Instructions

### Prepare npm environment

It's been recommended nvm to be used since it's a very quick and handy way to change between npm versions.

```
sudo apt-get update
sudo apt-get -y install build-essential libssl-dev curl git libfontconfig
curl https://raw.githubusercontent.com/creationix/nvm/v0.25.0/install.sh | bash
```

Next step is to exit and login into the user where nvm was installed in order the env to be picked up. Now, the npm environment should be configured. Node v4.0 is recommended which is compatible with ES6:

```
nvm install 4.0
nvm alias default v4.0
```

### Global npm prerequisites

A few libraries are needed to be installed on npm globally

```
npm -g install jspm phantomjs http-server
```

* [jspm] (http://jspm.io/): is a package manager, needed for installing all the es6 libraries
* [phantomjs] (http://phantomjs.org/): is a headless WebKit scriptable with a JavaScript API.
* [http-server] (https://www.npmjs.com/package/http-server): is a simple, zero-configuration command-line http server.


### Clone the SD repo and install all the libs

```
git clone git@github.com:edina/survey-designer.git
cd survey-designer
npm install
jspm install
```

### Create SD configuration

```
cp cfg.js.example cfg.js
```

The fields 
