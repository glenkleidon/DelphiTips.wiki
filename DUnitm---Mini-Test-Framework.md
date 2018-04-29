
![](https://github.com/glenkleidon/DelphiTips/blob/master/projectTemplates/MiniTest/MiniTest.ico?raw=true)
## DUnitm - Mini Test Framework [MiniTestFrameWork.pas](https://raw.githubusercontent.com/glenkleidon/DelphiTips/master/MiniTestFramework.pas)

How To videos on YouTube : [Using DUnitm - You Tube](https://www.youtube.com/playlist?list=PL42y13vA83auEzqLTzmkwnQuC6pyOxlQE)

A simple, fully functional XUnit style Test framework allowing Unit testing to be added to any console application.
DUnitm consists of only a single PAS.  A project template is included in the repo to add into Delphi's _New Projects_.

The reason for creating DUnitm (the 'm' stands for 'minimal') is that it can be included in any project without installing anything in the Delphi IDE and will work from the command line with (pretty much) any version of Delphi.  

The output will be something like this:

![Example Output of MiniTest](https://2.bp.blogspot.com/-IUHz-WmzpGo/Wd3_BR_xSHI/AAAAAAAACTM/faWUuduPoWkmwazV4-fv8EBY2WrDZKmdQCLcBGAs/s320/MiniTestFramework.png) 

Each Test is marked as Successful (green), Failed (red), Skipped (purple) or as Exceptions (cyan) and a summary of the output is shown at the end of each case and when all cases have been run.![DUnitM Screen Shot](https://www.galkam.com.au/images/opensource/DelphiTips/DUnitExample1ConsoleOutput.PNG)

### Classes and Cases, Sets and Runs
A **"Test"** is one or more _Assertions_ that you make about the outcome of a function, procedure call or condition (eg IsTrue, IsFalse or IsEqual).  A **"Test Case"** is Procedure that contains one or more tests for related conditions in the unit being tested.  A **"Set"** (a suite in XUnit) is set of Procedures consisting of 1 to _n_ Cases.  The results of a particular execution of your test cases is called a **"Run"**.  You can prepare a run (set up fixtures), and finalise them (tear down fixture) after the tests have been run.

### Why do we need a new Test framework?
DUnitm is great for coninuous delivery processes allowing test cases to be run during the build process. However, this is also something that DUnitX already provides.

DUnitm fulfils the role of the _Test framework for bundled packages_. It is ideal for including in a project bundle or component set.  

The modern approach to delivery of developer components is to use _packages_.  This is a more general term than a delphi component package (.DPK) however.  In this context a project will have a _package file_ which defines what specific versions of components are required for the project to compile. There is usually a way to request those packages when the project is first loaded and to update when ever the package file changes.  In the NodeJs world packages are typically managed by "npm" or "yarn" and in the .Net world this is done using "Nuget".  [Project Bundling](https://github.com/glenkleidon/bundles) is an packaging approach I am working towards for Delphi.  NOTE that the "GetIt" Package management tool included with the newest versions of Delphi does NOT meet this criteria - it is an online store for Components.  While this is a great tool, it does not provide the same functionality as npm, Yarn or NuGet.

In all these cases, a package consists of the code source, and/or ready to use binaries, other packages that the component set requires (package dependencies), and importantly a set of test cases to confirm that the components are working correctly in your environment after you install them.  That is where DUnitm fits in - it provides a Test framework that can be easily bundled in packages.

### Thread Safety.
DUnitm uses static functions and does not create any objects itself and is therefore leak proof.  However as at version 1 of Delphi tips, DUnitm is absolutely **_NOT_ thread safe** due to its use of global counters.  In very large projects there is likely to be great benefit in terms of performance if it were possible to execute all of the required test runs in parallel.  This may add a great time advantage in Integrated Delivery systems.  In fact that is can be easily achieved using records in modern delphi, however if versions of delphi prior to 2010 there is no support of record helpers or record methods making the solution far less elegant. Never-the-less thread safety is on the DUnitm roadmap.


## Example Code 

### Simple Test Run
The easiest way to use the DUnitm is using a simple test run.  Simple test runs allow you to run cases directly: There is no setup or teardown. The disadvantages of using a simple run is that encountering an exception will cause the run to stop without running all the tests. Simple test runs also don't support skipping a whole case.

To make a Simple Test run, create a console app, include MiniTestFramework.pas and the Unit/s your are trying to test.  You can add Test Case Procedures directly to your DPR or in a separate unit.
 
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

  // Add Test Case Procedures...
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
// Main Program
begin
 
  Title('Test cases for TLabelledEnum');
  
  Label_of_static_Type_Passes;
  Without_Labels_Labelled_Enums_match_Static_types;
  Static_Class_Function_Labelled_AsString_returns_labels_as_expected;

  TestSummary; 

end;
```
The steps are:
1. Give Test Run a Title with the **_Title_** function  
2. Call each Test Case Procedure in turn
3. Display the summary by calling **_TestSummary_**

### Standard Test Runs 
The recommended approach for using DUnitm is to create a console app, add MiniTestFramework.pas and a Test Unit to contain your test cases to the uses clause.  This keeps the test cases clean, closely related to the functions they test and more importantly, re-usable.

The Name of the test unit should reflect the name of the unit you are trying to test. Eg when testing _"MyUnit.pas"_ your test case unit should be called something like _"Test_MyUnit.pas"_  You could also create separate units for specific parts of your test unit (say if there are multiple classes in the unit).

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
  AddTestCase('JSON to Value Pairs', JSONTOValuePairs_Works_as_Expected);
  AddTestCase('Is URL Encoding', IsURLEncoding_works_as_expected);
  FinaliseSet(nil);
  RunTestSets;
  TestSummary;
  
  // add more test runs if desired
  Title('Test Cases For Specific Record Utils functions');
  PrepareSet(Setup);
  ...
end;
```
You could of course add a static function to the test unit called something like "RunTests" which makes your test case even more re-usable.

The steps are:
1. Give the Test Run a Title with the **_Title_** function  
2. Perform any setup required for the run by calling **_PrepareSet_** passing in the Setup Procedure (or nothing)
3. Add as many Test Cases as needed by calling **_AddTestCase_** passing in a description and a Test Procedure
4. Tear Down the Run by calling **_FinaliseSet_** passing in the Teardown Procedure (if needed)
5. Execute the Test Run by calling **_RunTestSets_**
6. Display the Summary by calling **_TestSummary_**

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
   NewCase('Example Test Set');

   // Describe
   NewTest('Checking Good Outcomes');
   // Arrange
   Expected :=1;
   // Act
   Result := SomeFunctionThatReturns1;
   // Assertions
   CheckisTrue(Expected=Result,'Using Is True');
   CheckisFalse(Result=1000,'Using IsFalse');
   CheckisEqual(Expected,Result,'Using IsEqual',SKIPPED); // dont fail on this test

   NewTest('Checking Failed Outcomes');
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

## DUnitm Interface Specification
The following functions are supported:

### Set and Case Functions
`Procedure Title(AText: string);` 
Specifies a Title for a RUN
+ AText: a string to show as the title.

`Procedure AddTestCase(ATestClass: string; AProcedure : TTestCaseProcedure; ASkipped:boolean=False; AExpectedException: string = '');` 

Adds a Test Case (Procedure) to the current Test Set
+ ATestClass: a string name for the Test Case
+ AProcedure: the Procedure containing the Tests (Assertions)
+ ASkipped: boolean, True if the case is to be skipped (default=false)
+ AExpectedException: a string containing the Exception Class Name or any part of the exception message 

`Procedure AddTestSet(ATestClass: string; AProcedure : TTestCaseProcedure; ASkipped:boolean=False; AExpectedException: string = '');` 

Deprecated in Favour of AddTestCase.  The naming of this method was incorrect as it suggested adding a Set to a Run rather than a Case to a Set.

`Procedure PrepareSet(AProcedure: TTestCaseProcedure);`

Instructs the RUN to begin a new test set and execute the indicated setup.  Note: if no setup is required, PrepareSet should still be called with a "nil" setup procedure
 + AProcedure: Procedure containing any required setup for the Set.
 
`Procedure FinaliseSet(AProcedure: TTestCaseProcedure);`

Instructs the RUN to finalise the results and add it to the summary and to execute the indicated tear down. _Note: if no tear-down is required, FinaliseSet should still be called with a "nil" setup procedure_

`Procedure FinalizeSet(AProcedure: TTestCaseProcedure);` 

Americanised wrapper for _FinaliseSet_

`Procedure RunTestSets;`

Executes the Test Run 

`Procedure NewTest(ACase: string; ATestClassName: string = '');`

Instructs the Test run to add a new Test to the Existing (or a New) Test Case;
+ ACase: the Description for the the Test

`Procedure NewTestSet(AClassName: string; ASkipped: boolean=false);`

Alternate form of _NewTest_ function.  Using this function may make more sense and read better in a simple run than _NewTest_.

`Procedure ExpectException(AExceptionClassName: string;AExpectForSet: boolean=false);`

Instructs the RUN that the Exception Class name is expected. 
 
`Procedure TestSummary;`

Outputs the Summary for the Current RUN.


### Assertions

`Function CheckIsEqual(AExpected, AResult: TComparitorType;  AMessage: string = ''; ASkipped: boolean=false): boolean;` 

Assertion that the Expected result matches the Actual Result.
+ AExpected : The expected outcome for the test
+ AResult : The Actual outcome of the test peformed
+ AMessage : Message to display if failed (default shows a comparison of tested values)
+ ASkipped : boolean, True to skip this test (default=false);

`Function  CheckIsTrue(AResult: boolean; AMessage: string = ''; ASkipped: boolean=false): boolean;`

Assertion that the condition in AResult _IS TRUE_
+ AResult : Any type of Boolean result
+ AMessage : Message to display if failed (default shows a comparison of tested values)
+ ASkipped : boolean, True to skip this test (default=false);

 + ```Function  CheckIsFalse(AResult: boolean; AMessage: string = ''; ASkipped: boolean=false): boolean;``` 
 
Assertion that the condition in AResult _IS FALSE_
+ AResult1 : Any type of supported datatype to be compared with AResul2
+ AResult2 : Any type of supported datatype to be compared with AResul1
+ AMessage : Message to display if failed (default shows a comparison of tested values)
+ ASkipped : boolean, True to skip this test (default=false);
 
`Function  CheckNotEqual(AResult1, AResult2: TComparitorType;  AMessage: string = ''; ASkipped: boolean=false): boolean;`

Assertion that Result 1 _DOES NOT EQUAL_ Result2
+ AResult1 : Any type of supported datatype to be compared with AResul2
+ AResult2 : Any type of supported datatype to be compared with AResul1
+ AMessage : Message to display if failed (default shows a comparison of tested values)
+ ASkipped : boolean, True to skip this test (default=false);
 
 
### Private Methods

`Procedure CheckException(AException: Exception);`
Checks an exception to confirm if it was expected or not 

`Function  NotImplemented(AMessage: string=''):boolean;`
Checks if a Message is the Not implemented method

`Function  DontSkip:Boolean;`
Instructs the run to _NOT_ skip the next test even if the case is entirely skipped.

`Function  TotalTests: integer;`
Calculates the test Totals.

`procedure ClassResults;`
(For Simple runs) Returns the current Test Case results

`Function ConsoleScreenWidth:integer;`
Determine the current console screen width for summary output

`Procedure Print(AText: String; AColour: smallint = FOREGROUND_DEFAULT);`

`Procedure PrintLn(AText: String; AColour: smallint = FOREGROUND_DEFAULT);`
Print functions to output text with the selected screen colour 
 + AText: text to be output
 + AColour: Colour for the text (colour constants must be used)

 

