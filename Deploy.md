This guide outlines the Survey Designer release procedure. 

### Config
The [.release.json](https://github.com/edina/survey-designer/blob/master/.release.json) configuration file defines which files need to be incremented and how. The files that are incremented are defined by:
```
"pkgFiles": ["package.json"],
```

### Build:

Generate a js bundle. Note: this not necessary if running `npm run release`.
```
$ npm run bundle
```

### Release
The [command](https://github.com/edina/survey-designer/blob/master/package.json#L9) for releasing SD is:
```
$ npm run release
```

There are three increment types: patch,  minor and major, the default is patch (e.g: 0.0.1 --> 0.0.2). For making minor or major releases run:

```
$ npm run release -- minor
$ npm run release -- major
```

### Manual deployment
* On the machine where this repo is located type:
```
$ ssh -i filename.pem pcapi@catwatch.edina.ac.uk "mkdir -p ~/survey-designer/x.x.x" && scp -r -i filename.pem dist/* pcapi@catwatch.edina.ac.uk:~/survey-designer/x.x.x
```
where filename.pem is the identity file, user the username, host the address where this repository is running and x.x.x the version number of the app to release

* Connect to host
```
$ ssh -i filename.pem -r user@host
```
* Change to the survey-designer directory
```
$ cd survey-designer
```
* Create a symbolic link to the new version (e.g. x.x.x)
```
$ ln -s x.x.x currentnew
```
* Rename current symbolic link to the new version
```
$ mv -T currentnew current
```
 
