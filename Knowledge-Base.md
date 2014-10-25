# General

## The engine runs without any config file: is it useless?

The NxBRE.dll assemblies provided with NxBRE do not need any configuration information to be used in an application.

Configuration information is needed for these two cases:

*     when running the unit tests,
*     when using any other values than the default ones for the different configurable parameters (see PDF documentation for more information). 

## Examples

Running the provided examples (`Discount`, `Login`, `FraudControl` and `TelcoRating`) requires to pass them a path to the place you have decompressed or SVN synchronized NxBRE.

You will find the command line syntax to use, with the list of parameters to pass, in `NxBRE3/RuleFiles/readme.html`. Here is a [link](https://github.com/ddossot/NxBRE/blob/master/NxBRE3/Rulefiles/readme.html) to the most recent version of this file. Note that it might not match your local version. 