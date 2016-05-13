## Release guide

This guide outlines the Survey Designer release procedure. 

### Config
The [.release.json](https://github.com/edina/survey-designer/blob/master/.release.json) configuration file defines which files need to be incremented and how. 

The files that are incremented are defined by:
```
"pkgFiles": ["package.json","bower.json"],
```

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

### Deploy:

* Create the dist files by bundling them or checkout the version you want to deploy
```
$ npm run bundle
$ git checkout tags/<version>
```

* Copy the cfg.js for the specific server to the dist folder:
```
$ scp <user>@<server>:~/<path for release_cfg.js dist/
```

* Copy the dist folder to the destination folder:
```
$ scp -r dist/* user@<server>:~/<dist folder>
```

* Create a symlink of the last deployed version to be the current one:
```
$ cd <dist>/releases
$ ln -s <latest version> current
```

* Configure apache to serve <dist>/current
