### Unit Tests

For some unknown reason phantomjs cannot pick up the local libs for running the tests. They need to be added as cdn libs. As a workaround, ensure that jspm mode is remote. 

```
$ jspm setmode remote
```

Then run tests:

```
$ npm run test
```

### E2E Tests
To execute end to end tests, ensure application is [deployed](https://github.com/edina/survey-designer/wiki/Deploy#build) and there is a running [pcapi](https://github.com/edina/survey-designer/wiki/Development-Environment#user-content-install-pcapi) and [SD server](https://github.com/edina/survey-designer/wiki/Development-Environment#user-content-run-server). To start [selenium](http://nightwatchjs.org/guide#running-the-selenium-server) server do:

```
$ java -jar <path/to/selenium/selenium-server-standalone-x.xx.x.jar
```

run tests:
```
$ ./scripts/nightwatch --test test/e2e/surveyDesigner/create_survey.js
```