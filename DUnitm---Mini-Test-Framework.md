
![](https://github.com/glenkleidon/DelphiTips/blob/master/projectTemplates/MiniTest/MiniTest.ico?raw=true)

## DUnitm - Mini Test Framework [MiniTestFrameWork.pas](https://raw.githubusercontent.com/glenkleidon/DelphiTips/master/MiniTestFramework.pas)

How To videos on YouTube : [Using DUnitm - You Tube](https://www.youtube.com/playlist?list=PL42y13vA83auEzqLTzmkwnQuC6pyOxlQE)

A simple, fully functional XUnit style Test framework allowing Unit testing to be added to any console application.
DUnitm consists of only a single PAS.  A project template is included in the repo to add into Delphi's _New Projects_.

The reason for creating DUnitm (the 'm' stands for 'minimal') is that it can be included in any project without installing anything in the Delphi IDE and will work from the command line with (pretty much) any version of Delphi.  

The output will be something like this:

![Example Output of MiniTest](https://raw.githubusercontent.com/glenkleidon/DelphiTips/master/Regular_Output.png) 

Note: Some developers may prefer the colour option specifically for Deuteranopia (Red-Green colour blindness) where the output looks like this:

![Colour Blind Output](https://raw.githubusercontent.com/glenkleidon/DelphiTips/master/RGCB_Output.png)

To enable Deuteranopia support, add a conditional define _*RG_COLOUR_BLIND*_ to the project as shown

![conditional Define](https://raw.githubusercontent.com/glenkleidon/DelphiTips/master/ConditionalDefine_RGCB.png)


Each Test is marked as Successful (green), Failed (red), Skipped (purple) or as Exceptions (cyan) and a summary of the output is shown at the end of each case and when all cases have been run.!

### Classes and Cases, Sets and Runs
A **"Test"** is one or more _Assertions_ that you make about the outcome of a function, procedure call or condition (eg IsTrue, IsFalse or IsEqual).  A **"Test Case"** is Procedure that contains one or more tests for related conditions in the unit being tested.  A **"Set"** (a suite in XUnit) is set of Procedures consisting of 1 to _n_ Cases.  The results of a particular execution of your test cases is called a **"Run"**.  You can prepare a run (set up fixtures), and finalise them (tear down fixture) after the tests have been run.

### Why do we need a new Test framework?
DUnitm is great for continuous delivery processes allowing test cases to be run during the build process. This is something that DUnitX also provides.

DUnitm fulfils the role of the _Test framework for bundled packages_. It is ideal for including in a project bundle or component set.    [Project Bundling](https://github.com/glenkleidon/bundles) is a packaging approach I am working towards for Delphi.  This follows the modern application development process using distributed version control systems to make projects portable into new and existing development environments with no IDE or project setup.

The modern approach to delivery of developer components is to use _packages_.  This is NOT the same thing as a delphi component package (.DPK) however.  In this context a project will have a _package file_ which defines what specific versions of components are required for the project to compile. There is usually a way to request those packages when the project is first loaded and to update when ever the package file changes.  In the NodeJs world packages are typically managed by "npm" or "yarn". In front-end JS development "Bower" has been used in the past, but npm and yarn have largely taken over. In the .Net world this is done using "Nuget", however Visual Studio 2015 and 2017 also support NPM and Bower inside the IDE.

In all these cases, a package consists of the code source, and/or ready to use binaries, other packages that the component set requires (package dependencies), and importantly a set of test cases to confirm that the components are working correctly in your environment after you install them.  That is where DUnitm fits in - it provides a Test framework that can be easily bundled inside packages.

NOTE that the "GetIt" Package management tool included with the newest versions of Delphi does NOT meet this criteria. GetIt is an online store for Components. While this is a great tool, it does not provide the same functionality as npm, Yarn or NuGet because the components are installed system wide, not as part of the project.

### Thread Safety.
DUnitm uses static functions and does not create any objects itself and is therefore leak proof.  However as at version 2 of Delphi tips, DUnitm is absolutely **_NOT_ thread safe** due to its use of global counters.  In very large projects there is likely to be great benefit in terms of performance if it were possible to execute all of the required test runs in parallel.  This may add a great time advantage in Integrated Delivery systems.  In fact that can be easily achieved using records in modern delphi, however versions of delphi prior to 2010 have no support of record helpers or record methods making the solution far less elegant. Never-the-less thread safety is on the DUnitm roadmap.

## Running Specific tests
In preparation for the new [DUnitm Test Runner](https://github.com/glenkleidon/DUnitmTestRunner), Versions of DUnitm after 2.0.0.4 include support for exporting Test Metadata.  The exported metadata returns unique test identifiers allowing individual test cases, sets or sections identified by title to be run at the command line.  Obviously **this for AUTOMATED tests and IDE extensions, and not intended for user level interactions**.

### Export Metadata
At the command line, any DUnitm test project with DUnitm 2.0.0.4 or later, will accept the /m switch. This will cause the test project to export metadata in tab delimited format showing the test metadata to the case level (Individual assertions are not shown).

`:> testMyproject /m`
```
C:\Users\glen\Documents\DUnitmTestRunner\Tests\Win32\Debug>TestLexer.exe /m
P       TestLexer                       716045043C2C1B1A1F52
T       TestLexer       Unit Test Cases for Delphi Lexer Project     7054541A4D1C22046709
S       TestLexer       Delphi Lexer Tests in TestDelphiLexer.pas   7C18101E58535B2F2650
E       TestLexer       Delphi Lexer Tests in TestDelphiLexer.pas   Check Comment returns false for empty string 
    7E0A1876736A3D32647B
```
#### MetaData format

|Type| Test Project Name | Title or Set Name | Test Name | Unique ID           |  
|----|-------------------|-------------------|-----------|---------------------| 
|P   | TestLexer         |                   |           | 716045043C2C1B1A1F52 |
|T   | TestLexer         | Unit Test Cases for Delphi Lexer Project  |  | 7054541A4D1C22046709 |
|S   | TestLexer         | Delphi Lexer Tests in TestDelphiLexer.pas |  | 7C18101E58535B2F2650 |
|E   | TestLexer         | Delphi Lexer Tests in TestDelphiLexer.pas | Check Comment returns false for empty string |7E0A1876736A3D32647B |
|E   | TestLexer         | Delphi Lexer Tests in TestDelphiLexer.pas | EOL Comments Located as expected | 48322C04711743331C63 |
|E   | TestLexer         | Delphi Lexer Tests in TestDelphiLexer.pas | Compiler Directive Located as expected | 76227A504E5A412C3306 |


|Type| Test Project Name             | 
|----|-------------------------------|
|  P     | Program                   |
|  T     | Title                     |
|  S     | Set Name                  | 
|  E     | Enabled Test              |
|  D     | Disabled (Skipped) test   |
|  C     | Disabled (Skipped) Case   |

#### Running specific tests
Individual Test Cases can be run using the corresponding IDs as command line parameters
eg run "Check Comment returns false for empty string" (Id=7E0A1876736A3D32647B) 

`TestLexer.exe 7E0A1876736A3D32647B`

run, "EOL Comments Located as expected" and "Compiler Directive Located as expected"

`TestLexer 48322C04711743331C63 76227A504E5A412C3306`

Run all _Cases_ in _*set*_ "Delphi Lexer Tests in TestDelphiLexer.pas" (id=7C18101E58535B2F2650)

`TestLexer.exe 7C18101E58535B2F2650`

With project with _*multiple Sets*_, under the same _title_ you can also use the title Identifier
Run all cases under the title "Unit Test Cases for Delphi Lexer Project" (id=7054541A4D1C22046709)

`TestLexer.exe 7054541A4D1C22046709`
 

## Example Code 

### Simple Test Run
The easiest way to use the DUnitm is using a simple test run.  Simple test runs allow you to run cases directly: There is no setup or teardown. The disadvantages of using a simple run is that encountering an exception will cause the run to stop without running all the tests unless you manually trap and check the exceptions. Simple test runs also don't support skipping a whole case.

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
1. Give the Test Run a Title with the **_Title_** function  
2. Call each Test Case Procedure in turn.  
   1. Each Case should include a test or tests added using the **_NewTest_** function
   2. Each Test should have Assertions using **_CheckIsEqual_**, **_CheckIsTrue_**, **_CheckIsFalse_** or **_CheckNotEqual_**
   3. Tests may also use **_ExpectException_** in conjunction with **_CheckException_** (which needs to be caught manually)
3. Display the summary by calling **_TestSummary_**

### Standard Test Runs 
The standard approach for using DUnitm is to create a console app, add MiniTestFramework.pas and a Test Unit to contain your test cases to the uses clause.  This keeps the test cases clean, closely related to the functions they test and more importantly, re-usable.  The Delphi Tips repo contains a Project Template for all versions of delphi.  The template allows you to create a new Unit test framework from the _New_ Menu item in Delphi.

![](https://github.com/glenkleidon/DelphiTips/blob/master/projectTemplates/NewUnitTest-D7.png?raw=true)

The Name of the test unit should reflect the name of the unit you are trying to test. Eg when testing _"MyUnit.pas"_ your test case unit should be called something like _"Test_MyUnit.pas"_  You could also create separate units for specific parts of your test unit (say if there are multiple classes in the unit).

There are two formats for creating a **_standard test run_**.
  1. A **Project Based** Test Run  - Cases are added in the Project (.dpr) file.
  2. An **Encapsulated** Test Run  - Cases are added in the initialization section of each Test unit.

Using the _**Encapsulated Test Run format is recommended**_ because it ensures units are re-usable and wont interfere with each other.  It also means that you don't have to copy the Test Procedure names around inside the unit and the DPR.  In Project based, the Test Procedure name appears 3 times in 2 files: In the Interface section, in the implementation and also in the DPR where it is called.  In the Encapsulated, each Test Procedure appears in just the implementation section and initialization of the Unit.

The Project based run has the advantage that it is easy to locate a failed test case or to add a skip because all cases are defined in one place.  Encapsulated makes this more difficult because you need to know which unit the test is defined in - so take care to name your tests so that you can easily identify which unit you want. 

### Project based Test Run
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
  NewSet('Example Test Set');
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

### Encapsulated Test Run:

The DPR always looks like this:
```
program TestRunnerTests;

{$APPTYPE CONSOLE}
{$R *.res}

uses
  SysUtils,
  MiniTestFramework,
  Test_RecordUtils in '..\..\Test_RecordUtils.pas';  // My Test unit

begin
  try
    Title('Test Cases For Tools used for RecordUtils');
    RunTestSets;
    TestSummary;

    if FindCmdLineSwitch('p') then
      readln;
  except
    on E: Exception do
      Writeln(E.ClassName, ': ', E.Message);
  end;

end.
```
And the Unit looks like this:
```
unit TestRecursiveFolderSearch;

interface
 Uses SysUtils, Test_RecordUtils;

implementation
 uses MiniTestFramework;

procedure Prepare;
begin
end;

procedure Finalise;
begin
end;

procedure JSONTOValuePairs_Works_as_Expected;
begin
 notImplemented;
end;

Procedure IsURLEncoding_works_as_expected;
begin
 notImplemented;
end;

initialization
  PrepareSet(Prepare);
  AddTestCase('JSON to Value Pairs', JSONTOValuePairs_Works_as_Expected);
  AddTestCase('Is URL Encoding', IsURLEncoding_works_as_expected);
  FinaliseSet(Finalise);

```

The steps are:
1. Give the Test Run a title with the **_Title_** function  
2. Name the set with **_NewSet_**
3. Perform any setup required for the run by calling **_PrepareSet_** passing in the Setup Procedure (or nothing)
4. Add as many Test Cases as needed by calling **_AddTestCase_** passing in a description and a Test Procedure
5. Tear Down the Run by calling **_FinaliseSet_** passing in the Teardown Procedure (if needed)
6. Execute the Test Run by calling **_RunTestSets_**
7. [Optionally] Create another set by repeating from steps 2
6. Display the Summary by calling **_TestSummary_**

### Test Cases
Test cases typically follow the standard pattern of Describe, Arrange, Act, Assert.  Look at the procedure we want to test in the example below  

**Example 1 (Simple Run)**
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
   CheckisTrue(Expected=Result,'Using IsTrue');
   CheckisFalse(Result=1000,'Using IsFalse');
   CheckisEqual(Expected,Result,'Using IsEqual',SKIPPED); // dont fail on this test

   // Describe
   NewTest('Checking Failed Outcomes');
   // Arrange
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
![DUnitM Screen Shot](https://www.galkam.com.au/images/opensource/DelphiTips/DUnitExample1ConsoleOutput.PNG)

For failed test comparisons, a powerful _**Difference Viewer**_ is included.  When a test fails, it is sometimes difficult to see where to outcomes are different.  The Difference viewer allows the result of a failure to be displayed as rows or columns and by default will select the most appropriate view dependent on the text to be displayed.
![](https://github.com/glenkleidon/DelphiTips/blob/master/Dunitm-differences.png?raw=true)

### Deferred Test Cases
When using an asynchronous pattern such as with an internal web server, it is useful to "deferred" test cases. For example the workflow for a web request client is like this:
  1. In your test case, create a web client.
  2. Add a new test to ensure that the client can connect to the web server successfully.
  3. Start a web server (within your test application) to service the client request
  4. Create an anonymous function that is a **delegate** for web server to service the client request.
  5. Include tests in your anonymous function to ensure the client has sent the correct data.
  6. Return a test result from the web server.
  7. Complete the test case for the client.

You can see, when actually executing, the client test in step 1 would not be executed until the server side functions in step 5 have completed.  This results in the Labels for the test cases on the server side to either override the client test which would then be displayed as server side tests or the server side tests to have the client label.

Deferred test cases allow for the client test to be delayed until after the server side call is completed.

```
   ...
   // Server side request handler
   PrepareWebServerResponse(Procedure (ARequest: TWebrequest; AResponse: TWebResponse)
      Begin
        // Anonymous Function to handle client request
        newTest('Server Side Test: Check for Correct content type');
        checkisTrue(ARequest.Headers.contain('Content-Type: application/json'));
        if (ARequest.body.contains('"test":"data") then 
        begin
          AResponse.Code = 200;
          AResponse.Body := 'OK';   
        end
        else 
        begin
          AResponse.Code := 400;
          AResponse.Body := 'Bad Request'; 
        end; 
      end);
     // Client side call - Happy case.
     TestClient := TWebClient.Create('http://localhost/TestFunction/);
     TestClient.ContentType := 'application/json';
     TestClient.Body := '{"test":"data"}'; 
     DeferTestCase('Web client connects to web server successfully');
     Try 
        if TestClient.SendRequest = 200 then DeferredTestSuccess else DeferredTestFail;
     Except
        on e: Exception do 
          DeferredTestException(E);
     end; 
     // Client Side Call - Sad Case...
```
The Outcome for this would be:

```
Test Set: Set 1
 Test Web client
  PASS-Server Side Test: Check for Correct content type
  PASS-Web client connects to web server successfully   
  ...
```
 


## DUnitm Interface Specification
The following functions are supported:

### Set Functions
#### Procedure Title(AText: string); 
Specifies a Title for a RUN
+ _AText_: a string to show as the title.

#### Procedure NewSet(ASetName: string);
+ _ASetName_: the name of the set 
Labels the Current Test Run. If this function is omitted in the preparation of a set, the default set name will be applied.

#### Procedure AddTestCase(ATestClass: string; AProcedure : TTestCaseProcedure; ASkipped:boolean=False; AExpectedException: string = ''); 
Adds a Test Case (Procedure) to the current Test Set
+ _ATestClass_: a string name for the Test Case
+ _AProcedure_: the Procedure containing the Tests (Assertions)
+ _ASkipped_: boolean, True if the case is to be skipped (default=false)
+ _AExpectedException_: a string containing the Exception Class Name or any part of the exception message 

#### Procedure AddTestSet(ATestClass: string; AProcedure : TTestCaseProcedure; ASkipped:boolean=False; AExpectedException: string = '');
**_Deprecated_** in Favour of AddTestCase.  The naming of this method was incorrect as it suggested adding a Set to a Run rather than a Case to a Set.

#### Procedure PrepareSet(AProcedure: TTestCaseProcedure);
Adds a Setup Procedure to the current test set.  Note: if no setup is required, PrepareSet should still be called with a "nil" setup procedure
 + AProcedure: Procedure containing any required setup for the Set.
 
#### Procedure FinaliseSet(AProcedure: TTestCaseProcedure); \[Alias: FinalizeSet\]
Adds a tear down to the current test set. _Note: if no tear-down is required, FinaliseSet should still be called with a "nil" setup procedure_
 + AProcedure: Procedure containing any required tear down for the set.
 
#### Procedure RunTestSets;
Executes the Test Run.

#### Procedure TestSummary;
Outputs the Summary for the Current RUN.


### Case Functions
#### Procedure NewCase(ATestCaseName: string);
(For Simple runs) adds a new test case to the run.  Not required for Test sets as the AddTestCase function adds the case name.
+ _ATestCaseName_: The name of the test case as it will appear in the output.

#### Procedure NewTest(ACase: string; ATestCaseName: string = '');
Instructs the Test run to add a new Test to the current Test Case;
+ _ACase_: the Description for the Test.
+ _ATestCaseName_: \[optional\] name of the test case.  (Typically only used internally)

#### Procedure NewTestCase(ACase: string; ATestCaseName: string = '');
**_Deprecated_** in Favour of NewTest. The naming of this function in earlier releases was incorrect as it suggested adding a new case to a set, rather than a new test to a case.

#### Procedure ExpectException(AExceptionClassName: string;AExpectForSet: boolean=false);
Instructs the RUN that the Exception Class name is expected. 

### Assertions
#### Function CheckIsEqual(AExpected, AResult: TComparitorType;  AMessage: string = ''; ASkipped: boolean=false): boolean; 
Assertion that the Expected result matches the Actual Result.
+ _AExpected_ : The expected outcome for the test
+ _AResult_ : The Actual outcome of the test peformed
+ _AMessage_ : Message to display if failed (default shows a comparison of tested values)
+ _ASkipped_ : boolean, True to skip this test (default=false);

#### Function  CheckIsTrue(AResult: boolean; AMessage: string = ''; ASkipped: boolean=false): boolean;
Assertion that the condition in AResult _IS TRUE_
+ _AResult_ : Any type of Boolean result
+ _AMessage_ : Message to display if failed (default shows a comparison of tested values)
+ _ASkipped_ : boolean, True to skip this test (default=false);

#### Function  CheckIsFalse(AResult: boolean; AMessage: string = ''; ASkipped: boolean=false): boolean; 
Assertion that the condition in AResult _IS FALSE_
+ _AResult1_ : Any type of supported datatype to be compared with AResul2
+ _AResult2_ : Any type of supported datatype to be compared with AResul1
+ _AMessage_ : Message to display if failed (default shows a comparison of tested values)
+ _ASkipped_ : boolean, True to skip this test (default=false);
 
#### Function  CheckNotEqual(AResult1, AResult2: TComparitorType;  AMessage: string = ''; ASkipped: boolean=false): boolean;

Assertion that Result 1 _DOES NOT EQUAL_ Result2
+ _AResult1_ : Any type of supported datatype to be compared with AResul2
+ _AResult2_ : Any type of supported datatype to be compared with AResul1
+ _AMessage_ : Message to display if failed (default shows a comparison of tested values)
+ _ASkipped_ : boolean, True to skip this test (default=false);

#### Procedure CheckException(AException: Exception);
Checks an exception to confirm if it was expected or not.  Note in simply runs, this method can be used in conjunction with _try except on e:exception do_ construct. 
+ _AException_: A Exception object descendant which will be tested against the expected exception for this test.


#### Procedure DeferTestCase(ATestName: string='')
Initiates a deferred test case 
+ _ATestCaseName_: \[optional\] name of the test case.  (Typically only used internally)

#### Procedure ResumeTestCase;
Completes the existing test case and resumes the deferred test case without specifying a success or failure.

#### Procedure DeferredTestSuccess;
Completes the test case and resumes the deferred test case with a success.

#### Procedure DeferredTestFail;
Completes the test case and resumes the deferred test case with a failure.

#### Procedure DeferredTestException(E: Exception);
Completes the test case and resumes the deferred test case with an exception.
+ _E : An exception object to be compared to the expected exception.

### Private Methods

#### Function NotImplemented(AMessage: string=''):boolean;
Checks if a Message is the Not implemented method
+ _AMessage_: \[optional\] A message to describe why the test is not implemented.

#### Function DontSkip:Boolean;
Instructs the run to _NOT_ skip the next test even if the case is entirely skipped.

#### Function TotalTests: integer;
Calculates the test Totals.

#### procedure CaseResults;
(For Simple runs) Displays the current Test Case results

#### procedure SetResults;
(For Simple runs) Displays the Current Set Results 

#### Procedure NextTestSet(ASetName: string);
Called by the Test Run to Roll the counters over to the next test Set
+ _ASetName_: The name of the current Set


#### Procedure NextTestCase(ACaseName: string; ASkipped: boolean=false);
Called by the test Run to roll the counters over to the next test Case
 + _ACaseName_: The name of the current case
 + _ASkipped_ : boolean, True to skip this test (default=false);

#### Function ConsoleScreenWidth:integer;
Determine the current console screen width for summary output

#### Function ConsoleCursorPosition: TScreenCoordinate;
Returns the position on screen of the cursor. This can be used to determine how many lines have been displayed.

#### Function SetConsoleBufferLength(Rows: smallInt): boolean;
Increases the screen buffer length (to assist with working out how many lines have been output)

#### Procedure Print(AText: String; AColour: smallint = FOREGROUND_DEFAULT);
#### Procedure PrintLn(AText: String; AColour: smallint = FOREGROUND_DEFAULT)`
Print functions to output text with the selected screen colour 
 + _AText_: text to be output
 + _AColour_: Colour for the text (colour constants must be used)

#### Procedure PrintLnCentred(AText: string; AChar: char;  AColour: smallint  FOREGROUND_DEFAULT);
Print a line of text centred on the screen with the leading and trailing character of _AChar_
 + _AText_: text to be output
 + _AChar_: character to lead and trail the text eg - or = 
 + _AColour_: Colour for the text (colour constants must be used)

### Procedure DisplayModeDefault(AEscapeCRLF: boolean=false);
 + _AEscapeCRLF: optionally escapes the CRLF (to more easily identify white space differences) 

Formats the display of the difference viewer to compare result underneath each other if the line will fit on the screen, OR by Side-by-side in columns if the text is too long.

### Procedure DisplayModeRows(AEscapeCRLF: boolean=false);
Forces the difference viewer to show result underneath each other. 
 + _AEscapeCRLF: optionally escapes the CRLF (to more easily identify white space differences) 

### Procedure DisplayModeColumns(AEscapeCRLF: boolean=false);
Forces the difference viewer to show results side-by-side in columns.
 + _AEscapeCRLF: optionally escapes the CRLF (to more easily identify white space differences) 
