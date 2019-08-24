### CLI

Alsatian has a CLI for easy use with your package.json or your favourite cli tool

```
alsatian [list of globs]

alsatian "./test/**/*.spec.ts" "./special-test.js"
```

#### CLI Options

You can change how Alsatian runs your tests using the available options

| Option                    | Alias  | Description                                                                  |
| ------------------------- | ------ | ---------------------------------------------------------------------------- |
| --help                    | -h     | Outputs info about how to use the CLI                                        |            
| --version                 | -v     | Outputs the version of the CLI                                               |            
| --tap                     | -T     | Will make Alsatian output in TAP format (to be consumed by a TAP reporter)   |             
| --timeout [number in ms]  | -t     | Sets the maximum time that a test can run for before failing (default 500ms) |             
| --hide-progress           | -H     | Stops printing progress updates (defaults to true if CI environment variable is set)            |

### Node.js

If you're more of a nodey person then you can use that too

```typescript
import { TestSet, TestRunner } from "alsatian";
import { TapBark } from "tap-bark";

// create test set
const testSet = TestSet.create();

// add your tests
testSet.addTestsFromFiles("./tests/you-want/to-add/**/*.spec.js");

// create a test runner
const testRunner = new TestRunner();

// setup the output
testRunner.outputStream
          // this will use alsatian's default output if you remove this
          // you'll get TAP or you can add your favourite TAP reporter in it's place
          .pipe(TapBark.create().getPipeable()) 
          // pipe to the console
          .pipe(process.stdout);

// run the test set
testRunner.run(testSet)
          // this will be called after all tests have been run
          .then((results) => done())
          // this will be called if there was a problem
          .catch((error) => doSomethingWith(error));
```

### Gulp

If instead you prefer to gulp it up you can write a task similar to how you'd work with Node.js

```typescript
import * as Gulp from "gulp";
import { TestSet, TestRunner } from "alsatian";
import { TapBark } from "tap-bark";

Gulp.task("test", (done: () => any) => {

    // create test set
    const testSet = TestSet.create();

    // add your tests
    testSet.addTestsFromFiles("./tests/you-want/to-add/**/*.spec.js");

    // create a test runner
    const testRunner = new TestRunner();

    // setup the output
    testRunner.outputStream
              // this will use alsatian's default output if you remove this
              // you'll get TAP or you can add your favourite TAP reporter in it's place
              .pipe(TapBark.create().getPipeable()) 
              // pipe to the console
              .pipe(process.stdout);

    // run the test set
    testRunner.run(testSet)
              // and tell gulp when we're done
              .then(() => done());
});
```