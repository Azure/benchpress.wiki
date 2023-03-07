This page is to document research spikes geared towards upskilling and learning.

# Publishing to PSGallery
Minimum Requirements to publish:
* Pass PSScriptAnalyzer
* Have a PowerShell Gallery account, and the API Key associated with it
* Ensure Required Metadata is in your item
* Use the pre-validation tools to ensure your item is ready to publish
* Publish the item to the PowerShell Gallery using the Publish-Module and Publish-Script commands
* Respond to questions or concerns about your item

Recommendations:
* We recommend updating the key regularly, which can be done using Reset Key on your My Account page.
* The recommendations for items from Microsoft products are:
  * Have multiple owners, with at least one being the name of the team that produces the item
  * Have the Author be a well-known team name (such as Azure SDK Team), or Microsoft Corporation
* To avoid errors, it is strongly recommended that you try the commands using -WhatIf -Verbose, before publishing

On deleting/unlisting:
* The PowerShell Gallery does not support permanent deletion of packages, because that would break anyone who is depending on it remaining available.
* Instead, the PowerShell Gallery supports a way to 'unlist' a package, which can be done in the package management page on the web site. When a package is unlisted, it no longer shows up in search and in any package listing, both on the PowerShell Gallery and using PowerShellGet commands. However, it remains downloadable by specifying its exact version, which is what allows the automated scripts to continue working.
	
Guided Walkthrough of Minimum Requirements to Publish (Local Development):
* Create a PSGallery account and generate an API key ([Creating and publishing an item - PowerShell | Microsoft Learn](https://learn.microsoft.com/en-us/powershell/scripting/gallery/how-to/publishing-packages/publishing-a-package?view=powershell-7.3#powershell-gallery-account-and-api-key))
* Generate a Module Manifest and fill in required information in the module manifest
  * New-ModuleManifest -Path <name of manifest file to create> -PassThru will create a new module manifest file for you with the template of the parameters you will need
  * After running that command, open your module manifest and edit the file to minimum required info
    * RootModule: name of PowerShell module you are publishing
    * ModuleVersion: SemVer versioning of module
    * Author
    * Description
    * Good to have: Tags, and ProjectURI
    * Expose functions to user through FunctionsToExport option
* Run checks on files [Creating and publishing an item - PowerShell | Microsoft Learn](https://learn.microsoft.com/en-us/powershell/scripting/gallery/how-to/publishing-packages/publishing-a-package?view=powershell-7.3#pre-validate-your-item)
  * Invoke-ScriptAnalyzer <path to powershell file>
  * Test-ModuleManifest <path to manifest file>
* Run a test publish to PSGallery using "WhatIf" flag
  * Publish-Module -Path ".\MyModule" -NugetAPIKey <PSGallery API Key> -WhatIf -Verbose
    * Check for any errors in output. If there are no errors, continue with actual publishing to PSGallery by removing the WhatIf flag
* Much of this walkthrough has been pulled from this blog: [How to Publish Your First PowerShell Gallery Package | Jeff Brown Tech](https://jeffbrown.tech/how-to-publish-your-first-powershell-gallery-package/)
* Source code can be found here: [JeffBrownTech/twilio-powershell-module: PowerShell module developed around Twilio API (github.com)](https://github.com/JeffBrownTech/twilio-powershell-module)
* Things to note: It seems that the psm1, psd1, and parent directory all must have the same name in order for Publish-Module to succeed
# Unit Testing in PowerShell/Pester
## Overview
* Pester follows a file naming convention *.Tests.ps1, and uses a simple set of functions: Describe, Context, It, Should and Mock to create a mini-DSL for writing your tests.
* Pester tests can execute any command or script that is accessible to a Pester test file. This includes functions, Cmdlets, Modules and scripts. Pester can be run locally, where it integrates well with Visual Studio Code, and it can of course be integrated into a build script in a CI pipeline.
* https://pester.dev/docs/quick-start
## Importing
* Usually, you will have a file under test (.ps1) and then the test file (.Tests.ps1)
    * To get the functions in the file under test into scope of the test file, we will dot-source (import) the file inside of BeforeAll i.e. 
      ```
      BeforeAll {
        . $PSScriptRoot/Get-Planet.ps1
      }
      ```
      For modules:
      ```
      BeforeAll {
        Import-Module MyModule
      }
      ```
## Mocking
* Pester provides a set of Mocking functions making it easy to fake dependencies and also to verify behavior
  * Mock the behavior of ANY powershell command.
  * Verify that specific commands were (or were not) called.
  * Verify the number of times a command was called with a set of specified parameters.
* When unit testing within modules, mocking is a bit different
  * All calls to Mock and Should -Invoke have had the -ModuleName MyModule parameter added. This tells Pester to inject the mock into the module's scope, which causes any calls to those commands from inside the module to execute the mock instead.
  * If you want to write a unit test for private, non-exported members of a module, you would not use the above technique when it comes to mocking.
    * With Pester's InModuleScope command, you can cause entire sections of your test script to execute inside the targeted script module. This gives you access to non-exported members of the module
    * For example:
      ``` 
      BeforeAll {
        Import-Module MyModule
      }
			
      Describe "Unit testing the module's internal Build function:" {
		
        It 'Outputs the correct message' {
          InModuleScope MyModule {
            $testVersion = 5.0
            Mock Write-Host { }
	
            Build $testVersion
			
            Should -Invoke Write-Host -ParameterFilter {
              $Object -eq "a build was run for version: $testVersion"
            }
          }
        }
      }
      ```
    * The Mock and Should -Invoke calls no longer need -ModuleName MyModule parameter
* https://pester.dev/docs/usage/mocking#description
* https://pester.dev/docs/usage/modules

# GitVersion
* GitVersion can be used in a Continuous Server pipeline to generate a version number that both labels the build itself and makes the different version variables available to the rest of the build pipeline.
* Configuring GitVersion is tightly tied with the repositories branching strategy. GitVersion can be configured to work with almost any branching strategy. GitVersion docs cover GitHubFlow and GitFlow branching strategies, so it is recommended to go with one of the two. https://gitversion.net/docs/learn/branching-strategies/overview
  * GitVersion has a good compare and contrast of the two strategies, but for our project it is probably best we go with GitHubFlow https://gitversion.net/docs/learn/branching-strategies/githubflow/examples
    * GitHub uses and the branching strategy most open source projects use
    * Mainline development on main.
    * Work on feature branches, merge into main via a pull request.
    * Does not have a way to manage/maintain old releases.
    * Only allows working on a single release at a time.
* When using GitHubFlow branching strategy, GitVersion uses their default versioning mode which is called "Continuous Delivery". Their definition is as follows:
  * Your code is automatically built and tested
  * If any of the automated tests fail, the team's #1 priority is to fix the build
  * If the build is green, the application can be deployed at any time
    * Ideally the business should make that decision
    * The same artifacts which were built and tested should be deployed
    * That means no rebuilding everything when you are deploying
* How Continuous Delivery affects GitVersion:
  * There will be multiple candidates to deploy to production and it is a human choice to deploy. This means that GitVersion will build the same semantic version until that version is deployed. For instance:
    * 1.1.0+5
    * 1.1.0+6
    * 1.1.0+7 <-- This is the artifact we release, tag the commit which created this version
    * 1.1.1+0
  * Tags are required in this mode to communicate when the release is done as it's an external manual process.
* This means there will still be a small manual process when it comes to using GitVersion, and that is tagging commits when you are ready to do a release
* There are also other ways to increment manually: https://gitversion.net/docs/reference/version-increments
* Takeaway is that GitVersion will help you automate some parts of applying SemVer like autoincrementing metadata and taking things like tags/branch names/commit messages to generate versions. The strength here is that GitVersion has a GitHub Action plugin to use this during your GitHub Actions. It can calculate the version of your build and map the version output to other jobs in your GitHub action to use. https://github.com/GitTools/actions/blob/main/docs/examples/github/gitversion/execute/usage-examples.md
* In our case, this will be helpful to overwrite the Powershell manifest with the correct version number of our Powershell modules.

# Options for a local repository
* For this project, we want a personal repository for testing publication of our module. To create a local repo, we first [register](https://learn.microsoft.com/en-us/powershell/scripting/gallery/how-to/working-with-local-psrepositories?view=powershell-7.3#registering-a-local-repository) a source. This source is usually a url or a file share where we can upload modules to. Then, we test [publishing](https://learn.microsoft.com/en-us/powershell/scripting/gallery/how-to/working-with-local-psrepositories?view=powershell-7.3#publishing-to-a-local-repository) our BenchPress code with that registered gallery.
  * Use `Register-PSRepository` with a created repository; which is passed in to the `-Repository` parameter for `Publish-Module`
* Here are the options we spiked on:
1. [Internal NuGet.Server](https://learn.microsoft.com/en-us/nuget/hosting-packages/nuget-server) - **My recommendation - We will convert to .NET Core, and containerize to use during pipeline process; destroy once we're done with it**
	* Pros - Validates requirements (API key + dependencies). Can run containerized.
	* Cons - More work to setup
2. [Local file share feed](https://learn.microsoft.com/en-us/nuget/hosting-packages/local-feeds)
	* Pros - Easy to set up; doesn’t check required key so can use the same API key as prod
	* Cons - No validation or security
3. Azure Artifacts Feed
	* Pros - Easy to set up
	* Cons - Uses Azure Devops
4. Github Packages registry
	* Pros - integrates with GitHub and GitHub actions
	* Cons - haven't explored if it can support PowerShell specific publishing
5. [NuGet Gallery](https://github.com/NuGet/NuGetGallery#build-and-run-the-gallery-in-arbitrary-number-easy-steps) (What powers nuget.org)
	* Pros - Uses Github; has features to support searching and exploring packages; fully featured
	* Cons - Too complicated for our use case; to run in Azure you need a SQL database, Local File System/Azure Storage Account, and a web frontend
6. [PS Private Gallery Project](https://github.com/PowerShell/PSPrivateGallery) (deprecated a few years ago; would not recommend)
	* Pros - Instance of PS Gallery you can control
        * Cons - Deprecated a few years ago

## Setting up a Local NuGet Server
* If you want to set up and run a local NuGet.Server, follow the instructions [here](https://learn.microsoft.com/en-us/nuget/hosting-packages/nuget-server). Below is an overview of the steps taken and notes on some snags you might hit along the way.
1. Create an empty ASP.NET Web application in Visual Studio and add the NuGet.Server package to it. I used Visual Studio to do this.
    > "Installing NuGet.Server converts the empty Web application into a package source. It installs a variety of other packages, creates a 'Packages' folder in the application, and modifies web.config to include additional settings (see the comments in that file for details)."
    * A `Web.config` file is created that allows editing of the behavior of the feed. This is not all of the options, but they have comments describing each:
      * requireApiKey
      * packagesPath
      * allowOverrideExistingPackageOnPush
      * enableDelisting
    > Adding the nuget.server can create dupes in 'web.config' which will fail the project when it's run. I had two `<compilation debug="true" targetFramework="4.6" />`

2. Once the server is created, you must register it.
      * Using `Register-PSRepository -Name LocalPSRepo -SourceLocation https://localhost:44395/nuget -PublishLocation https://localhost:44395/nuget -InstallationPolicy Trusted`
      * You can use `Get-Repository` to confirm it registered.
      * For the `nugetApiKey`, I had to use `Read-Host` to pass it into PowerShell securely: `$nuGetApiKey = Read-Host "Enter a Password" -AsSecureString`
        * Alternatively, you can disable the `requireApiKey` in `web.config` to not need it when publishing to the repo, making testing faster.

3. Once you register your local repository, you can start testing publishing your module.
      * To create a module and have it be visible by `Publish-Module`, you need to have a manifest file.
        * Using `New-ModuleManifest -Path ~benchpress\TestManifest.psd1 -PassThru`. You can then fill out the details required based on [these](https://learn.microsoft.com/en-us/powershell/scripting/gallery/how-to/publishing-packages/publishing-a-package?view=powershell-7.3#required-metadata-for-items-published-to-the-powershell-gallery) recommendations.

4. Use `Publish-Module -Path '~\benchpress' -Repository LocalPSRepo -NuGetApiKey $nuGetApiKey` to publish your module.
      * To see if it uploaded, run `Find-Module -Name benchpress -Repository LocalPSRepo`

# Custom Assertions
- [Should](https://pester.dev/docs/commands/Add-ShouldOperator) will automatically pass on values from pipeline to your function as `$ActualValue`
   - `Add-ShouldOperator` allows you to create custom Should assertions;
Code Snippet for Creating a simple `BeAvailable` custom assertion:
```Powershell
#Requires -Module Pester
using module ./public/classes/ConfirmResult.psm1

function BeAvailable ($ActualValue, [switch] $Negate, [string] $Because) {
    <#
    .SYNOPSIS
        Checks provided ConfirmResult Object to see if it is available
    .EXAMPLE
        "$result | Should -BeAvailable

        Checks if result is successful. This should pass.
    .EXAMPLE
        $result | Should -Not -BeAvailable

        Checks if result is not successful. This should pass.
    #>
    # If successful, this should be a True boolean
    
    Write-Host "yeet"
    [bool] $succeeded = $ActualValue.Success
    if ($Negate) { $succeeded = -not $succeeded }

    if (-not $succeeded) {
        if ($Negate) {
            $failureMessage = "Resource not available. This was supposed to fail."
        }
        else {
            $failureMessage = "Resource not available. This failed $Because."
        }
    }

    return [pscustomobject]@{
        Succeeded      = $succeeded
        FailureMessage = $failureMessage
    }
}

Add-ShouldOperator -Name BeAvailable `
    -InternalName 'BeAvailable' `
    -Test ${function:BeAvailable} `
    -Alias 'BA'
    #-SupportsArrayInput
```

Code to use `BeAvailable`. This is after adding the `ResourceAvailable.psm1` file and module to `BenchPress.Azure.psd1`:

```Powershell
Describe 'Verify Resource Group Exists Using Custom Assertion' {
  it 'Should contain a resource group named testrg' {
    #arrange
    $rgName = "testrg"

    #act
    $result = Confirm-AzBPResourceGroup -ResourceGroupName $rgName

    #assert
    $result | Should -BeAvailable
  }
}
```
- `Should `invokes these parameters:
   - `ActualValue`: The value passed to Should to assert. Ex: `$result| Should -BeAvailable`
   - `Negate`: Internal switch/bool parameter used to declare if the user called Should -Not
   - `CallerSessionState`: Used by some internal assertions to invoke code in the user's state. This can usually be ignored.
- Remaining bound parameters, typically matching the parameters you accept in your assertion, like `ExpectedValue`, `Because`, `MyCustomParameter `etc.
   - `ExpectedValue `can be used to compare actual value to
   - `Because` lets users/developers customize error messages
- `Should `returns object with following properties:
   - `Succeeded`: Bool result of assert
   - `FailureMessage`: Message to the user explaining why the assert failed, typically in the format `Expected <expected value>, but got <actual value>`. If the function supports the commonly used `-Because` parameter, this property should include that message.
- **Huge Con**: There is a limit to how many custom operators you can register in a single session.
PowerShell only allows 32 parameter sets due to a uint-bitmask used to tag which sets a parameter is included in. When the 33rd (or more) operators are added using Add-ShouldOperator it overflows and won't work. The new operator name will use a built-in behavior. Pester currently includes 26 operators, leaving only 6 functional slots for custom assertions per session. ([Link](https://github.com/pester/Pester/pull/2231))

# PowerShell Error Handling
## True PowerShell errors
### Non-terminating errors
- Issued by cmdlets or functions to signal failure with respect to specific inputs while continuing to process further (pipeline) input by default.
- This allows potentially long-running commands to run to completion, despite partial failure. The errors reported can then be inspected via the error records collected in automatic variable `$Error`, allowing reprocessing of only the failed objects later.
- Note, however, that is possible for all input objects to cause nonterminating errors, amounting to complete failure overall.
- does not terminate the current statement (pipeline): processing continues with further input objects, if present.
- is output to PowerShell's error stream, which in the console prints in red with detailed context information
- is logged in the automatic `$Error` collection
### Script-terminating (fatal) errors
- By default, they abort the entire enclosing script as well as any calling scripts. On the command line, a single statement or a list of statements submitted together can be thought of as an implicit script.
  - Only a try / catch or Trap statement can prevent that.
- The only way to directly trigger such an error is with the `Throw` keyword.
- terminates the entire script
- is output to PowerShell's error stream
- is logged in the automatic `$Error` collection (which only matters if the session isn't terminated as a whole)
### Statement-terminating errors
- are the (statement-level) counterparts to non-terminating errors: they terminate the enclosing statement (pipeline or expression) and are issued to signal that a statement encountered a problem that doesn't allow it to meaningfully start or continue processing.
- Important:
  - Statement-terminating errors truly only terminate the statement at hand. By default, the enclosing script continues to run.
  - The statement that is terminated is only the immediately enclosing statement; therefore, for instance, a statement-terminating error that occurs in the (`-Process`) script block of a `ForEach-Object` call does NOT terminate the pipeline as a whole.
- Situations in which statement-terminating errors occur:
  - PowerShell's fundamental inability to even invoke a command generates a statement-terminating runtime error, namely:
    - A non-existent command
      ```
      nosuch -l  # no such command exists
      ```
    - A cmdlet or function call with invalid syntax, such as incorrect parameter names or missing or mistyped parameter values:
      ```
      Get-Item -Foo # -Foo is an invalid parameter name
      Select-Object -First notanumber # -First expects an [int]
      ```
    - Attempting to call another script that fails to parse (that is syntactically invalid)
  - While rare, cmdlet invocations that succeed syntactically can themselves generate statement-terminating errors, such as based on the contents of parameter values (not caught by parameter validation) or the state of the environment.
  - terminates the current statement, but the script continues processing
  - is output to PowerShell's error stream.
  - is logged in the automatic `$Error` collection.
## Default Logging
- Errors are logged in memory (for the duration of the session) in the global automatic `$Error` variable in reverse chronological order (most recent error first; i.e., `$Error[0]` refers to the most recent error):
  - `$Error` is a collection of type `[System.Collections.ArrayList]` and the errors are stored as error records of type `[System.Management.Automation.ErrorRecord]` that wrap the underlying .NET exception, which all errors ultimately are (instances of `[System.Exception]` or a derived type).
  - You can clear the collection anytime with `$Error.Clear()`
  - Errors are NOT logged in the following circumstance:
    - When non-terminating errors occur in a cmdlet / advanced function to which -ErrorAction Ignore was passed
### Modifying the default error actions and logging behavior
- Via common parameter `-ErrorAction` or preference variable `$ErrorActionPreference`:
  - Determines how PowerShell responds to a non-terminating error, an error that doesn't stop the cmdlet processing. For example, at the command line or in a script, cmdlet, or provider, such as the errors generated by the `Write-Error` cmdlet.
  - The `$ErrorActionPreference` variable takes one of the ActionPreference enumeration values: SilentlyContinue, Stop, Continue, Inquire, Ignore, Suspend, or Break. Can use a cmdlet's `ErrorAction` common parameter to override the preference for a specific command.
  - doesn't affect how PowerShell responds to terminating errors that stop cmdlet processing
## Catching terminating errors with Try/Catch
- Important: Only terminating errors (of either type) can be caught this way, and Try / Catch is effective irrespective of the current `$ErrorActionPreference` value (and any `-ErrorAction` common parameter, which fundamentally only applies to non-terminating errors). `Write-Error -ErrorAction "Stop"` turns non-terminating errors to terminating errors.
- Inside a Catch Block:
  - Automatic variable `$_` contains the `[System.Management.Automation.ErrorRecord]` instance representing the terminating error at hand.
  - You can use just `Throw` (without an argument) to re-throw the error at hand.
- You can be selective with the exceptions that you catch. Exceptions have a type and you can specify the type of exception you want to catch and have multiple catch blocks. You can also catch multiple types at once.
## Reporting Custom Errors
### Non-terminating Errors
- The `Write-Error` cmdlet is designed to generate non-terminating errors:
  - `Write-Error "Not an existing file: $_"` wraps the message in a `[System.Management.Automation.ErrorRecord]` instance and outputs it to the error stream.
### Terminating Errors
- Statement-terminating errors:
  - PowerShell has NO keyword- or cmdlet-based mechanism for generating a statement-terminating error.
  - The workaround - available in advanced functions only - is to use `$PSCmdlet.ThrowTerminatingError()`:
    - Note: Despite the similarity in name with the Throw keyword (statement), this truly only generates a statement-terminating error.
- Script-terminating errors:
  - Use the `Throw` keyword.
  - Any object can be thrown, including none. In the context of a Catch handler (as part of a Try / Catch statement), not specifying an object causes the current exception to be re-thrown.
    ```
    throw "Could not find: $path"
    throw [System.IO.FileNotFoundException] "Could not find: $path"
    throw [System.IO.FileNotFoundException]::new()
    throw [System.IO.FileNotFoundException]::new("Could not find path: $path")
  - Unless the object thrown already is of type `[System.Management.Automation.ErrorRecord]`, PowerShell automatically wraps the object in an instance of that type and stores the object thrown in that instance's `.TargetObject` property.

## Useful Links
- <https://github.com/MicrosoftDocs/PowerShell-Docs/issues/1583>
- <https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-exceptions?view=powershell-7.3>

# Service Principal Evaluation Design Decision

The issue of whether BenchPress should support evaluating Service Principal configurations has a couple of vectors:

* Bicep (and the underlying ARM) does not have the capability to create a Service Principal
* Terratest (as a model for testing IAC) does not support evaluating a Service Principal
* Best practices in IAC and CI/CD would suggest that Service Principals should not be created in IAC and CI/CD pipelines.

It is for these reasons that it is not recommended that evaluating Service Principals be added as a feature to BenchPress.




