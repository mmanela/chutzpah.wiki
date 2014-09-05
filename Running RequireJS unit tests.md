# Running RequireJS unit tests

As of version 3.0 Chutzpah has specialized support for running tests using RequireJS. Below are two simple examples, for more complex examples which demonstrate Mocha, Jasmine, Qunit and TypeScript please check out the [url:Samples folder|https://chutzpah.codeplex.com/SourceControl/latest#Samples/] in the source tree.

## RequireJS with QUnit using JavaScript

In this sample there is a RequireJS module in the base folder and a test file in the tests/base folder. Below I show the file structure of the sample and the source of the test file and the code file tests.

**File Structure**


    chutzpah.json
    require-2.1.8.js 
     
    base/
      core.js 
     
    tests/
      base/
        base.qunit.test.js


**core.js**


    define(function () {
        return {
            version: 8
        };
    });


**base.qunit.test.js**


    define(['base/core'],
        function (core) {
            module("base/core");
            test("will return correct version from core", function () {
                var version = core.version;
                equal(version, 8);
            });
        });


The key to being able to run the base.qunit.test.js test file is to set up the chutzpah.json file. This sample uses the following chutzah.json file:


    {
        "Framework": "qunit",
        "TestHarnessReferenceMode": "AMD",
        "TestHarnessLocationMode": "SettingsFileAdjacent",
        "References" : [
            {"Path" : "require-2.1.8.js" } 
        ]
    }


The chutzpah.json file is making use of a few new settings in version 3.0.  Setting **TestHarnessReferenceMode** to **AMD** tells Chutzpah that we are running tests that use the AMD style. In this mode Chutzpah will not insert references (discovered from ///<reference comments and the test file into the test harness. Instead it will inject a require statement in the test harness with the right path to the file under test.  I then list explicitly which references I want injected into the test harness (in this case just require.js). The settings file should be place at the root of your AMD project (i.e. where you want all your paths relative to) and you should set the **TestHarnessLocationMode** to be **SettingsFileAdjacent** which places the generated harness in the same folder.

With this setup you can run chutzpah as follows:


    chutzpah.console.exe tests\base\base.qunit.test.js


## RequireJS with QUnit using TypeScript

This is the same example as above expect with everything converted to TypeScript. To be able run this example there are a couple extra settings in the Chutzpah.json file.

**File Structure**


    chutzpah.json
    require-2.1.8.js
    require.d.ts
    qunit.d.ts 
     
    base/
      core.ts 
     
    tests/
      base/
        base.qunit.test.ts 


**core.ts**


    export var version = 8;


**base.qunit.test.ts**


    import core = require('base/core');
     
    QUnit.module("base/core");
    test("will return correct version from core", function () {
        var version = core.version;
        equal(version, 8);
    });


The TypeScript versions of these files make use of TypeScript’s nice import/require syntax which make its cleaner to write code in the AMD style.

The chutzpah.json file needed to run this sample is:

    {
       "Framework": "qunit",
       "TestHarnessReferenceMode": "AMD",
       "TestHarnessLocationMode": "SettingsFileAdjacent",
       "TypeScriptModuleKind": "AMD",
       "References" : [
          { "Path": "require-2.1.8.js" },
          { "Path": "require.d.ts", "IncludeInTestHarness": "false" },
          { "Path": "qunit.d.ts", "IncludeInTestHarness": "false" },
          { "Path": "base", "IncludeInTestHarness": "false" }
        ]
    }
    

This chutzpah.json file is a bit more complicated than the one in the previously.It sets **TypeScriptModuleKind** to **AMD**, which tells the TypeScript compiler to emit AMD define statements. It also has a few additional **References** path entries. There are references for the .d.ts files to satisfy type checking. Then we reference the base folder so that Chutzpah will recursively scan that folder and find all files in it. This is important since Chutzpah needs to find all the .ts files in order to convert them to JavaScript. Chutzpah will also use these discovered .ts files to generate a RequireJS map setting that maps from the original file names to the temporary names that Chutzpah creates after conversion. All of these additional path references have **IncludeInTestHarness** set to **false**. This tells Chutzpah to not generate a script reference for these files inside of the generated test harness. For the .d.ts files we don’t want script tags and for all the files in the base directory are going to load them using RequireJS so we must not include them a second time using a script tag.

For more complicated examples look at the [url:Samples folder|https://chutzpah.codeplex.com/SourceControl/latest#Samples/] in the source tree.