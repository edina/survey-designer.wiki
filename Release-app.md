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
