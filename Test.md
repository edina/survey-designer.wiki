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

Make sure that all the npm dependencies are installed:
```
npm install
```

To run end to end tests download and start [selenium](http://nightwatchjs.org/guide#running-the-selenium-server) server, then run tests:
```
$ ./nightwatch --test test/e2e/surveyDesigner/create_survey.js
```