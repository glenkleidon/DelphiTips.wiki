
![](https://github.com/glenkleidon/DelphiTips/blob/master/projectTemplates/MiniTest/MiniTest.ico?raw=true)
## DUnitm - Mini Test Framework [MiniTestFrameWork.pas](https://raw.githubusercontent.com/glenkleidon/DelphiTips/master/MiniTestFramework.pas)

A simple, fully functional XUnit style Test framework allowing Unit testing to be added to any console application.
DUnitm consists of only a single PAS.  A project template is included in the repo to include in Delphi's New Projects.

The reason for creating DUnitm (the 'm' stands for 'minimal') is that it can be included in any project without installing anything in the Delphi IDE and will work from the command line with (pretty much) any version of Delphi.  

The output will be something like this:

![Example Output of MiniTest](https://2.bp.blogspot.com/-IUHz-WmzpGo/Wd3_BR_xSHI/AAAAAAAACTM/faWUuduPoWkmwazV4-fv8EBY2WrDZKmdQCLcBGAs/s320/MiniTestFramework.png) 

Each Test Case is marked as Successful (green), Failed (red), Skipped (purple) or as Exceptions (cyan) and a summary of the output is shown at the end.![DUnitM Screen Shot](https://1drv.ms/i/s!Av_zcmBmMI2Ajmm51JsNuYFOh_X-)

DUnitm fulfils the role of the Test framework for bundled packages. It is ideal for including in a project bundle or component set.

The modern approach to delivery of developer components is to use _packages_.  This is a more general term than a delphi component package (.DPK) however.  In this context a project will have a _package file_ which defines what specific versions of components are required for the project to compile. There is usually a way to request those packages when the project is first loaded and to update when ever it the package file changes.  In the NodeJs world packages are typically managed by "npm" or "yarn" and in the .Net world this is done using "Nuget".  [Project Bundling](https://github.com/glenkleidon/bundles) is an packaging approach I am working towards for Delphi.  NOTE that the "GetIt" Package management tool included with the newest versions of Delphi does NOT meet this criteria - it is an online store for Components.  While this is a great tool, it does not provide the same functionality as npm, Yarn or NuGet.

In all these cases, a package consists of the code source, perhaps ready to use binaries, any other packages that the component set requires (package dependencies), and importantly a set of test cases to confirm that the components are working correctly in your environment after you install them.  That is where DUnitm fits in - it provides a Test framework that can be easily bundled in packages.

### Classes and Cases, Sets and Runs
A **"Test Case"** is an _Assertion_ that you make about the outcome of a function, procedure call or condition (eg IsTrue, IsFalse or IsEqual).  A **"Case"** is Procedure that can have multiple tests cases (where more than 1 test is checked for a given case).  A **"Set"** (a suite in XUnit) is set of Procedures consisting of 1 to _n_ Cases.  The results of a particular execution of your test cases is called a **"Run"**.  You can prepare a run (set up fixtures), execute the run  and then finalise them (tear down fixture).

## Example Code 

### Simple Test Run
The easiest way to use the DUnitm is using a simple test run.  Simple test runs allow you to run cases directly: There is no setup or teardown. The disadvantages of using a simple run is that encountering an exception will cause the run to stop without running all the tests. Also, you can't skip a whole case.

To make a Simple Test run, create a console app, include MiniTestFramework.pas and the unit the Unit/s your are trying to test. Add Procedures to your DPR (or in a separate unit) to contain your test cases.
 
``` 
program UnitTestLabelledEnum;
{
  Example of A simple DUnitm Test run
}

{$APPTYPE CONSOLE}

uses
  SysUtils,
  MiniTestFramework in '..\MiniTestFramework.pas',
  DelphiEnum in '..\..\DelphiEnum.pas';  // unit I want to test

  // Add Cases...
  procedure Label_of_static_Type_Passes;
  begin
    ...
  end;
  
  Procedure Without_Labels_Labelled_Enums_match_Static_types;
  begin
   ...
  end;

  Static_Class_Function_Labelled_AsString_returns_labels_as_expected;
  begin
    ...
  end;

begin
 
  Title('Test cases for TLabelledEnum');
  
  Label_of_static_Type_Passes;
  Without_Labels_Labelled_Enums_match_Static_types;
  Static_Class_Function_Labelled_AsString_returns_labels_as_expected;

  TestSummary; 

end;
```
The steps are:
1. Give Test Run a Title with the *_Title_* function  
2. Call Each Test Case Procedure in turn
3. Display the Summary by calling *_TestSummary_*

### Standard Test Runs 
The recommended approach is to create a console app, add MiniTestFramework.pas and a Test Unit to contain your test cases to the uses clause.  The Name of the test unit should reflect the name of the unit you are trying to test. Eg when testing _"MyUnit.pas"_ your test case unit should be called something like _"Test_MyUnit.pas"_
Here is an example using standard test runs.  

```
program UnitTestRecordUtils;
{
  Example of Standard DUnitm Test runs
}

{$APPTYPE CONSOLE}

uses
  SysUtils,
  MiniTestFramework in '..\MiniTestFramework.pas',
  Test_RecordUtils in '..\..\Test_RecordUtils.pas';  // My Test unit

begin
 
  Title('Test Cases For Tools used for RecordUtils');
  PrepareSet(nil);
  AddTestSet('JSON to Value Pairs', JSONTOValuePairs_Works_as_Expected);
  AddTestSet('Is URL Encoding', IsURLEncoding_works_as_expected);
  FinaliseSet(nil);
  RunTestSets;
  TestSummary;
  
  // add more test runs if desired
  Title('Test Cases For Specific Record Utils functions');
  PrepareSet(Setup);
  ...
end;
```

The steps are:
1. Give the Test Run a Title with the *_Title_* function  
2. Perform any setup required for the run by calling *_PrepareSet_* passing in the Setup Procedure (or nothing)
3. Add as many Test Cases as needed by calling *_AddTestSet_* passing in a description and a Test Procedure
4. Tear Down the Run by calling *_FinaliseSet_* passing in the Teardown Procedure (if needed)
5. Execute the Test Run by calling *_RunTestSets_*
6. Display the Summary by calling *_TestSummary_*

### Test Cases
Test cases typically follow the standard pattern of Describe, Arrange, Act, Assert.  Look at the procedure in the example below  

**Example 1**
```
program DUnitMExample1;

{$APPTYPE CONSOLE}

uses
  SysUtils,
  MiniTestFramework in '..\MiniTestFramework.pas';

  function SomeFunctionThatReturns1: integer;
  begin
    result := 1;
  end;
```
Here is the Test Case..
```
  Procedure Example_Test_Set_Shows_Expected_Result;
  var Expected, Result : integer;
  begin
   // Set up a new Case and reset case level counters. (Not needed for a Standard run)
   NewTestSet('Example Test Set');

   // Describe
   NewTestCase('Checking Good Outcomes');
   // Arrange
   Expected :=1;
   // Act
   Result := SomeFunctionThatReturns1;
   // Assertions
   CheckisTrue(Expected=Result,'Using Is True');
   CheckisFalse(Result=1000,'Using IsFalse');
   CheckisEqual(Expected,Result,'Using IsEqual',SKIPPED); // dont fail on this test

   NewTestCase('Checking Failed Outcomes');
   Expected :=2;
   // Act
   Result := SomeFunctionThatReturns1;
   // Assertions
   CheckisTrue(Expected=Result,'Using IsTrue should fail');
   CheckisFalse(Result=1000,'Using IsFalse should pass');
   CheckisEqual(Expected,Result,'Using IsEqual should fail'); // dont fail on this test
  end;
```
And the main program 
```
begin
  try
   Title('Test cases for TLabelledEnum');

   Example_Test_Set_Shows_Expected_Result;

   TestSummary;

  except
    on E: Exception do
      Writeln(E.ClassName, ': ', E.Message);
  end;
end.
```

![Example Output](https://1drv.ms/i/s!Av_zcmBmMI2AjmvASAElr4W7eBpv)

## DUnitm Interface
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


