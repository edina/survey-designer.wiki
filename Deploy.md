This guide outlines the Survey Designer release procedure. 

### Config
The [.release.json](https://github.com/edina/survey-designer/blob/master/.release.json) configuration file defines which files need to be incremented and how. The files that are incremented are defined by:
```
"pkgFiles": ["package.json"],
```


### Build:

Create the main.js, main.js.map files by bundling them
```
$ npm run bundle
```

This script is included on the released one.

### Release
The [command](https://github.com/edina/survey-designer/blob/master/package.json#L8) for releasing SD is:
```
$ npm run release
```

There are three increment types: patch,  minor and major, the default is patch (e.g: 0.0.1 --> 0.0.2). For making minor or major releases run:

```
$ npm run release -- minor
$ npm run release -- major
```