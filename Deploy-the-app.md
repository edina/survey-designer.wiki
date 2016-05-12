Release Instructions:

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
