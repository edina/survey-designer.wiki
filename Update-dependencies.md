A guide for updating jspm and npm dependencies. 

NPM is a package manager responsible for installing the libraries that are used for running all the [procedures](https://github.com/edina/survey-designer/blob/master/package.json#L6-L13) such as lint, release, validate.

JSPM is a browser manager responsible for installing es6 libraries or es5 libraries imported in an es6 way and converting the code to es5 on the fly. There are 3 ways of compiling the code (traceur, babel, typescript). In the development of Survey Designer, the traceur compiler has been selected. 

## NPM

2 basic commands are needed to be known. The way to install and update the [packages](https://github.com/edina/survey-designer/blob/master/package.json#L29-L43) that are involved on this project.

```
npm install
npm update
```

## JSPM

### Installation

JSPM is responsible for loading all the [dependencies](https://github.com/edina/survey-designer/blob/master/package.json#L45-L64) of the actual application.

For installing all the jspm dependencies the cmd below needs to be run:

```
jspm install
```

For installing a new library, it could be installed either through npm or github:

* install pcapi through npm:
```
jspm install npm:pcapi
```

* install jquery through jspm:
```
jspm install jquery 
```

* install bootstrap through github:
```
jspm install github:twbs/bootstrap@^3.3.4 
```

Every time that the libraries are updated or new ones are installed the config.js is being generated which is the configuration file that defines of where each dependency is located. **Make sure that the mode of the jspm is remote when config.js is pushed to github, otherwise travis will fail.**

```
jspm setmode remote
```

### Update
According to jspm documentation the way to update existing libraries is:
```
jspm update
```

If you need to update the compiler then:
```
jspm dl-loader --latest
```

Finally, if the update command doesn't work for updating libraries, then try to uninstall and install the library. For example, there was an issue of updating the pcapi.js, so what had to happen is:

```
jspm uninstall npm:pcapi
jspm install npm:pcapi
```