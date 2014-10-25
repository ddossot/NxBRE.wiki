# Knowledge Base

## General

### First Steps

NxBRE does not expose in any way the rules to the development environment: the rules are interpreted by the engine itself. The responsibility of the application is to expose information to the rule engine so it can process the rules.

If you work with the Flow Engine, the information is exposed as pure objects via the engine Context ; if you work with the Inference Engine, the information is exposed as facts (which are basic pieces of data - predicates - related together by a named relationship : eg. "A is the father of B", A and B are predicates and "is the father of" is the fact type).

So the steps an application does are the following:

*     load a rule file in the engine,
*     expose information to the engine,
*     ask the engine to process,
*     analyze the deductions made by the engine. 

This only amounts to a few lines of code in NxBRE:

#### Flow Engine

    IFlowEngine bre = new BREImpl();
    bre.Init(new XBusinessRulesFileDriver(ruleFile))
    bre.RuleContext.SetObject("TestObject", tobj);
    bre.Process();
    // check the modifications made on tobj

#### Inference Engine

    IInferenceEngine ie = new IEImpl();
    ie.LoadRuleBase(new RuleML09NafDatalogAdapter(ruleFile, FileAccess.Read));
    ie.Assert(new Fact("is the father of", new Individual("John Smith"), new Individual("Kyle Smith"));
    ie.Process();
    // query the fact base for deducted facts or directly have the engine affect business objects via events

_NB. these code fragments are just a samples, there are factories and other helpers that can be used. _

### Examples

Running the provided examples (`Discount`, `Login`, `FraudControl` and `TelcoRating`) requires to pass them a path to the place you have decompressed or SVN synchronized NxBRE.

You will find the command line syntax to use, with the list of parameters to pass, in `NxBRE3/RuleFiles/readme.html`. Here is a [link](https://github.com/ddossot/NxBRE/blob/master/NxBRE3/Rulefiles/readme.html) to the most recent version of this file. Note that it might not match your local version. 

### The engine runs without any config file: is it useless?

The `NxBRE.dll` assemblies provided with NxBRE do not need any configuration information to be used in an application.

Configuration information is needed for these two cases:

*     when running the unit tests,
*     when using any other values than the default ones for the different configurable parameters (see PDF documentation for more information). 
