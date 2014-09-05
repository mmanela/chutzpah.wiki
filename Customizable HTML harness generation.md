Chutzpah tries its best to work for as many types and configurations of projects. However, there will always be projects where Chutzpah’s assumptions just don’t hold true. To help support these projects Chutzpah now allows you to take complete ownership of the template it uses to generate the html test harness. 

**Be warned this is an advanced feature, by taking ownership of this template you are responsible for keeping it up-to-date with newer additions Chutzpah makes in later releases. Also, by editing this template Chutzpah can no longer make any guarantees that features like Code Coverage will still work.**

If that bold text did not scare you off continue on :)

To use this functionality you should start by making a copy of existing copy of the Chutzpah test harness template that is checked in (QUnit, Mocha, Jasmine). These templates contain a bunch of JavaScript and HTML embedded with special Chutzpah placeholders. These placeholders are where Chutzpah inserts text and tags it generates when examining your test files. As of version 3.0 the harness contains the following placeholders:

| Placeholder | Description |
| ----------- | ----------- |
| @@TestFrameworkDependencies@@ | The test framework file references (like QUnit.js) and any references marked as IsTestFrameworkFile. |
| @@CodeCoverageDependencies@@ | The code coverage framework file references (like Blanket.js). This will be empty when not running code coverage. |
| @@ReferencedCSSFiles@@ | The CSS references. |
| @@TestHtmlTemplateFiles@@ | Any test html template files discovered. |
| @@ReferencedJSFiles@@ | Reference for all JS files discovered that your test files are dependent on. |
| @@TestJSFile@@ | The reference for the file under test. This will be empty if in AMD mode. |
| @@AMDTestPath@@ | The AMD path to the file under test. |
| @@AMDModuleMap@@ | A mapping of AMD paths from original test dependencies to ones generated after running TypeScript or CoffeeScript conversion. |

You can edit this copy to your liking and then place it somewhere in your project. To get Chutzpah to use this template set the following in your chutzpah.json file:

    {
      "CustomTestHarnessPath": "path\\to\\customQUnit.html"
    }

Chutzpah will use this template and generate a test harnesses out of it.