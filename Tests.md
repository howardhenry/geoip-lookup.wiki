### Unit and integration tests
[Mocha](https://mochajs.org/) is used as the test framework for unit and integration tests along with the [Chai](http://chaijs.com/) assertion library and [Sinon](http://sinonjs.org/) for spies, stubs and mocks. [Nock](https://github.com/node-nock/nock) and [Supertest](https://github.com/visionmedia/supertest) are used for HTTP mocking and HTTP assertions respectively.

**IMPORTANT:**
- Following the same pattern of initializing environment variables via .env files, environment variables must also be initialized for running tests. Some integration tests, test against the real ScaCap DEV API. So, you must create the file ./envs/test.env with the appropriate values for DE or UK API.
- Although our integration tests are designed to only make non-altering API calls (eg. `GET`), it is advised to only test against the DEV environment instead of PROD.
- Since we're testing against the ScaCap DEV API, you must be connected to the VPN when running tests

### Test Coverage
[Istanbul](https://www.npmjs.com/package/istanbul) is used to help ensure reasonable test coverage for the application.

**NOTE:** Only files that have at least one test will be included in the overall coverage report.