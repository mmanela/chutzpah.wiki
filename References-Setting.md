The references setting allows you to specify which files/folders to use/scan to find references. This is useful since it replaces the need to the `///<reference` comments. This setting is a list of path entries each which can contain the following arguments:

| Name | Description |
| ---- | ----------- |
| Path |	The path to either a file or a folder. If given a folder, it will be scanned recursively. This path can be relative to the location of the chutzpah.json file. |
| Includes	| This is an optional array of include glob patterns. This is used when the Path is a folder. Only files matching the Include pattern will be added. |
| Excludes	| This is an optional array of exclude glob patterns. This is used when the path is a folder. All files matching the exclude pattern will not be added. |
| IncludeInTestHarness	| This determines if the reference should be injected into the test harness. When referencing files like .d.ts or files that you plan to load using require.js you should set this to false. Defaults to true. |
| IsTestFrameworkFile	| Indicated that this references should be placed directly after the test framework files (like QUnit.js) in the test harness. This ensures that this file is injected into the test harness before almost all other files. Defaults to false. |
| ExpandReferenceComments | This option (which default to false), indicates that you want Chutzpah to open the referenced file and search for reference comments (e.g. /// <reference).
| TemplateOptions | Additional options to specify if this reference is an HTML file to determine how Chutzpah should treate it |



The template options object contains the following properties

| Name | Description |
| ---- | ----------- |
| Mode | The mode tells Chutzpah how to inject this template. Either **Raw** (directly inject into body) or **Script** ( wrap in a script tag) |
| Id   | If mode is set to script, determines what Id attribute value to place on the script tag |
| Type | If mode is set to script, determines what Type attribute value to place on the script tag |


## Examples

Include files named a.js and b.js:

    {
        "References": [
            { "Path": "../a.js" },
            { "Path": "b.js"}
        ]
    }

Include all .js files in a folder unless their name contains the word Resource:

    {
        "References": [
            { "Path": "src/Code", "Includes": ["*.js"], "Excludes": ["*Resource*"] }
        ]
    }


Include an HTML template injected into the body.

    {
        "References": [
            { "Path": "template.html" }
        ]
    }



Configure an HTML template to be wrapped in a script tag with an Id and Type (good for AngularJS projects)

    {
        "References": [
            { "Path": "template.html", "TemplateOptions": {"Mode": "Script", "Id": "MyTemplate", "Type": "text/ng-template" }
        ]
    }