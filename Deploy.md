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
$ scp -i filename.pem -r dist/ user@host:survey-designer
```
where filename.pem is the identity file, user the username and host the address where this repository is running.

* Connect to host
```
$ ssh -i filename.pem -r user@host
```
* Change to the survey-designer directory
```
$ cd survey-designer
```
* Rename dist directory to the VERSION_NUMBER (see version key from package.json)
```
$ mv dist VERSION_NUMBER
```
* Create a symbolic link to the new version
```
$ ln -s VERSION_NUMBER currentnew
```
* Rename current symbolic link to the new version
```
$ mv -T currentnew current
```
 
