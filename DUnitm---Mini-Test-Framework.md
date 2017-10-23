
![](https://github.com/glenkleidon/DelphiTips/blob/master/projectTemplates/MiniTest/MiniTest.ico?raw=true)
## DUnitm - Mini Test Framework [MiniTestFrameWork.pas](https://raw.githubusercontent.com/glenkleidon/DelphiTips/master/MiniTestFramework.pas)

A fully functional DUnit style Test framework.  It is simple to use and only requires the single pas file in a console application.  For a fuller experience, a project template is also included in the repo.

The reason for creating DUnitm (the 'm' stands for 'minimal') is that it can be included in any project without installing anything in the Delphi IDE and will work from the command line with (pretty much) any version of Delphi.  

It is ideal for including in a project bundle or component set and is inspired by the "package" based approach to components used in NodeJs.  A NodeJs Package typically includes source, a ready to use utility and a set of test cases to confirm its functionality before using.  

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

