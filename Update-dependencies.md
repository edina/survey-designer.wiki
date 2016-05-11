A guide for updating jspm and npm dependencies. 

NPM is a package manager responsible for installing the libraries that are used for running all the [procedures](https://github.com/edina/survey-designer/blob/master/package.json#L6-L13) such as lint, release, validate.

JSPM is a browser manager responsible for installing es6 libraries or es5 libraries imported in an es6 way and converting the code to es5 on the fly. There are 3 ways of compiling the code (traceur, babel, typescript). In the development of Survey Designer, the traceur compiler has been selected. 

### NPM

2 basic commands are needed to be known. The way to install and update the [packages](https://github.com/edina/survey-designer/blob/master/package.json#L29-L43) that are involved on this project.

```
npm install
npm update
```

### JSPM

JSPM is responsible for loading all the [dependencies](https://github.com/edina/survey-designer/blob/master/package.json#L45-L64) of the actual application.
