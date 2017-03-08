## Environment variables
In development, you may add these variables to a convenience .env files in a directory, `envs` at the root of your project. Before starting the app in development, create the following files:
- `./envs/dev.env`   // Dev
- `./envs/prod.env`  // Prod
- `./envs/test.env`  // Tests

Each file will contain the environment variables to be initialized for each environment-country pair. Add environment-specific variables on new lines in the form of `NAME=VALUE`. See [dotenv](https://www.npmjs.com/package/dotenv) for usage.

| Variable | Required | Description                                                                                |
|----------|----------|--------------------------------------------------------------------------------------------|
| DEBUG    | NO       | Set to *true* to enable debug log messages (defaults to `false`)                           |
| PORT     | NO       | Port on which to start the application (defaults to `9000`)                                |
| NODE_ENV | NO       | Application environment: `test`, `development` or `production` (defaults to `development`) |