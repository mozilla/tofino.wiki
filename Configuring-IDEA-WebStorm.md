## Run configuration

This is the equivalent of `npm run dev`.  Select *Run > Edit Configurations*, tap *+*, then choose *npm*.  Set *command* to `run-script` and *scripts* to `dev`.

## Single-file test configuration

This is the equivalent of `npm test path/to/test-file`.  Navigate to your test file in WebStorm.  Right click the test file's title in the tab bar at the top.  After *Run ...* and *Debug ...*, you should see a *Create test-file...* with a brown Mocha "M" icon.  Choose that.  Everything should be configured automatically, but set *Extra Mocha options* to `--compilers js:babel-register`.  (By default, Mocha inside WebStorm ignores `test/mocha.opts`; this enables Babel in test files.)