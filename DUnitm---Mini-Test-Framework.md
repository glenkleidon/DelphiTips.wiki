
![](https://github.com/glenkleidon/DelphiTips/blob/master/projectTemplates/MiniTest/MiniTest.ico?raw=true)
## DUnitm - Mini Test Framework [MiniTestFrameWork.pas](https://raw.githubusercontent.com/glenkleidon/DelphiTips/master/MiniTestFramework.pas)

A fully functional DUnit style Test framework.  It is simple to use and only requires the single pas file in a console application.  For a fuller experience, a project template is also included in the repo.

The reason for creating DUnitm (the 'm' stands for 'minimal') is that it can be included in any project without installing anything in the Delphi IDE and will work from the command line with (pretty much) any version of Delphi.  

It is ideal for including in a project bundle or component set and is inspired by the "package" based approach to components used in NodeJs.  A NodeJs Package typically includes source, a ready to use utility and a set of test cases to confirm that the utility is working correctly in your environment. 

### Classes and Cases, Sets and Runs
A **"Test Case"** is a check to confirm the outcome of a function, procedure call or condition.  A **"Case"** can have multiple tests cases (where more than 1 test is checked for a given case).  A **"Set"** (a suite in XUnit) can have 1 to _n_ Cases.  The results of a particular execution of your test cases is called a **"Run"**.  You can prepare a run (set up fixtures) and finalise them (tear down fixture).

## Example Code 

### Simple Test Run
The simplest way to use the DUnitm is using a simple test run.  Simple test runs allow you to run cases directly: There is no setup or teardown. The disadvantages of using a simple run is that encountering an exception will cause the run to stop without running all the tests and you can't skip a whole case.

Create a console app and include MiniTestFramework.pas and the unit the Unit/s your are trying to test. Add Procedures to your DPR (or in a separate unit) to contain your test cases.
 
``` 
Title('Test cases for TLabelledEnum');

Label_of_static_Type_Passes;
Without_Labels_Labelled_Enums_match_Static_types;
Static_Class_Function_Labelled_AsString_returns_labels_as_expected;

TestSummary; 
```
The steps are:
1. Give Test Run a Title with the _Title_ function  
2. Call Each Test Case Procedure in turn
3. Display the Summary by calling _TestSummary_

### Standard Test Runs 
The recommended approach is to create a console. Add MiniTestFramework.pas to the uses and a Test Unit to contain your test cases. The Name of the test unit should reflect the name of the unit you are trying to test. Eg when testing _"MyUnit.pas"_ your test case unit should be called something like _"Test_MyUnit.pas"_
Here is an example using standard test runs.  

```
Title('Test Cases For Tools used for RecordUtils');
PrepareSet(nil);
AddTestSet('JSON to Value Pairs', JSONTOValuePairs_Works_as_Expected);
AddTestSet('Is URL Encoding', IsURLEncoding_works_as_expected);
FinaliseSet(nil);
RunTestSets;
TestSummary;

// add more test runs if desired
Title('Test Cases For Some other Model');
PrepareSet(Setup);
...
```
The steps are:
1. Give the Test Run a Title with the _Title_ function  
2. Perform any setup required for the run by calling _PrepareSet_ passing in the Setup Procedure (or nothing)
3. Add as many Test Cases as needed by calling _AddTestSet_ passing in a description and a Test Procedure
4. Tear Down the Run by calling _FinaliseSet_ passing in the Teardown Procedure (if needed)
5. Execute the Test Run by calling _RunTestSets_
6. Display the Summary by calling _TestSummary_

![Example Output of MiniTest](https://2.bp.blogspot.com/-IUHz-WmzpGo/Wd3_BR_xSHI/AAAAAAAACTM/faWUuduPoWkmwazV4-fv8EBY2WrDZKmdQCLcBGAs/s320/MiniTestFramework.png) 

### Using Mini Test Framework
The following functions are supported:
```Procedure Title(AText: string);``` 
Specifies a Title for the RUN
 + ```Procedure AddTestSet(ATestClass: string; AProcedure : TTestCaseProcedure; ASkipped:boolean=False; AExpectedException: string = '');``` 
 + ```Procedure PrepareSet(AProcedure: TTestCaseProcedure);``` 
 + ```Procedure FinaliseSet(AProcedure: TTestCaseProcedure);``` 
 + ```Procedure FinalizeSet(AProcedure: TTestCaseProcedure);``` 
 + ```Procedure RunTestSets;``` 
 + ```Procedure NewTestCase(ACase: string; ATestClassName: string = '');``` 
 + ```Procedure NewTestSet(AClassName: string; ASkipped: boolean=false);``` 
 + ```Function  CheckIsEqual(AExpected, AResult: TComparitorType;  AMessage: string = ''; ASkipped: boolean=false): boolean;``` 
 + ```Function  CheckIsTrue(AResult: boolean; AMessage: string = ''; ASkipped: boolean=false): boolean;``` 
 + ```Function  CheckIsFalse(AResult: boolean; AMessage: string = ''; ASkipped: boolean=false): boolean;``` 
 + ```Function  CheckNotEqual(AResult1, AResult2: TComparitorType;  AMessage: string = ''; ASkipped: boolean=false): boolean;``` 
 + ```Procedure ExpectException(AExceptionClassName: string;AExpectForSet: boolean=false);``` 
 + ```Procedure CheckException(AException: Exception);``` 
 + ```Function  NotImplemented(AMessage: string=''):boolean;``` 
 + ```Function  DontSkip:Boolean;``` 
 + ```Function  TotalTests: integer;``` 
 + ```Procedure TestSummary;``` 
 + ```procedure ClassResults;``` 
 + ```Function  ConsoleScreenWidth:integer;``` 
 + ```Procedure Print(AText: String; AColour: smallint = FOREGROUND_DEFAULT);``` 
 + ```Procedure PrintLn(AText: String; AColour: smallint = FOREGROUND_DEFAULT);``` 

### Classes and Cases, Sets and Runs
A "Test Case" is a check to confirm the outcome of a function, procedure call or condition.  A Case can have multiple tests cases (where more than 1 test is checked for a given case).  A "Set" (a suite in XUnit) can have 1 to _n_ Cases.  The results of a particular execution of your test cases is called a "Run".  You can prepare a run (set up fixtures) and finalise them (tear down fixture).

![Example Output of MiniTest](https://2.bp.blogspot.com/-IUHz-WmzpGo/Wd3_BR_xSHI/AAAAAAAACTM/faWUuduPoWkmwazV4-fv8EBY2WrDZKmdQCLcBGAs/s320/MiniTestFramework.png)

