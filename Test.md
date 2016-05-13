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

For running end to end tests you need firstly to download and start selenium server, check the [documentation](http://nightwatchjs.org/guide) and then go and run the tests:
```
./nightwatch --test test/e2e/surveyDesigner/create_survey.js
```