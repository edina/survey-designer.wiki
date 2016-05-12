### Release guide

This guide is for releasing a new version of Survey Designer. The release procedure is based on [release-it](https://www.npmjs.com/package/release-it) library. There's a configuration file, [.release.json](https://github.com/edina/survey-designer/blob/master/.release.json), for defining which files need to be incremented and how. 

The files that are incremented are defined by:
```
"pkgFiles": ["package.json","bower.json"],
```

The default increment type is:
```
"increment": "patch",
```
which is for incrementing 0.0.1 --> 0.0.2. Other types of increment are minor and major. 

The [script](https://github.com/edina/survey-designer/blob/master/package.json#L8) for releasing SD is:
```
npm run release
```

For making minor or major releases you need to run:

```
npm run release -- minor
npm run release -- major
```

### Deployment Instructions:

* Create the dist files by bundling them or checkout the version you want to deploy
```
npm run bundle
git checkout tags/<version>
```

* Copy the cfg.js for the specific server to the dist folder:
```
scp <user>@<server>:~/<path for release_cfg.js dist/
```

* Copy the dist folder to the destination folder:
```
scp -r dist/* user@<server>:~/<dist folder>
```

* Create a symlink of the last deployed version to be the current one:
```
cd <dist>/releases
ln -s <latest version> current
```

* Configure apache to serve <dist>/current
