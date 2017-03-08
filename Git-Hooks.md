In an effort to keep the project repository up-to-date with clean code git hooks have been created to run *code quality/style* and *test* scripts before `commit`ting and before `push`ing changes. If any of the scripts in the hooks below report an error the commit/push will be aborted, which encourages you to fix the code quality/style/test issues before proceeding.

Git hooks are managed via [husky](https://www.npmjs.com/package/husky) which allows adding the appropriates scripts to run via the `scripts` block in the package.json.

**NOTE:** In exceptional cases, you have the option to skip the hooks by simply adding the `--no-verify` flag to the commit or push command (`git commit -m "<YOUR_MSG>" --no-verify` or `git push --no-verify`)

#### Pre-commit
Before each commit, only code quality (eslint) checks will be made. The following commands will be automatically run: `npm run eslint-cli`

#### Pre-push
Before each push, only tests will be run. The following command will be automatically run: `npm run test-cli`
