## Always Use The Code Formatter
Ensure your new code has passed through the [Automatic CodeFormatter](RADProgrammer-Style-Guide-Code-Formatter) _with the RADProgrammer custom profile active_ **before committing** the code to the main developer branch.

## Assume Case Sensitivity
Case typically does not matter in Pascal, however code should always be written in a case-sensitive matter for readability and consistency purposes

## Assume These Items Are Deprecated
* Consider `with` to be deprecated and not used
* Consider `goto` as usually worse than `with` but can, on rare occasions, simplify very ugly code
* Consider the System.DateUtil methods `YearsBetween`, `MonthsBetween`, `YearSpan`, and `MonthSpan` as deprecated and use alternatives

* Do not utilize `inline variables` (first introduced in 10.3 in November 2018) until the tooling catches up. Some examples include:
  * Formatting:
    * [RSP-22089 Code Formatter Fails on Inline Vars](https://quality.embarcadero.com/browse/RSP-22089)
    * [RSP-22909 Formatting of inline var is weird](https://quality.embarcadero.com/browse/RSP-22909)
    * [RSP-28531 Wrong formatting for inline vars](https://quality.embarcadero.com/browse/RSP-28531)
    * [RSS-1466 Code does not auto-format correctly](https://embt.atlassian.net/servicedesk/customer/portal/1/RSS-1466)
  * Refactoring:
    * [RSP-30155 When using inline variable, Refactor->Rename and Declare Variable functions do not work properly](https://quality.embarcadero.com/browse/RSP-30155)
    * [RSP-32507 Inline variable breaks the Methods drop-down box in Navigation Toolbar](https://quality.embarcadero.com/browse/RSP-32507) _Marked as "Fixed" in RAD Studio 11, Release 3_
    * [RSP-33176 Extract method refactoring broken by inline var definition](https://quality.embarcadero.com/browse/RSP-33176)
    * [RSP-33365 In-block variables break the "Find references"](https://quality.embarcadero.com/browse/RSP-33365)
    * [RSP-36998 Refactoring fails when using inline var delcarations](https://quality.embarcadero.com/browse/RSP-36998)
  * Selection Expansion: (Ctrl-W)
    * [RSP-33550 Code Expansion Breaks with Inline Variables](https://quality.embarcadero.com/browse/RSP-33550)
  * Debugging:
    * [RSP-23096 Incorrect debugger values](https://quality.embarcadero.com/browse/RSP-23096) _Marked as "Fixed" in RAD Studio 12.2_ in RSP-23056
    * [RSP-23056 Repeated inline var declaration causes repeated debugger variable display](https://quality.embarcadero.com/browse/RSP-23056) _Marked as "Fixed" in RAD Studio 12.2_
    * [RSP-37209 Breakpoints of inline method are shown active but are not hit](https://quality.embarcadero.com/browse/RSP-37209)
    * [RSP-39997 Debugger seems not able to handle trivial Delphi program using inline variable declarations](https://quality.embarcadero.com/browse/RSP-39997)  _Marked as "Fixed" in RAD Studio 12 Athens_
    * [RSS-898 Delphi Debugger shows wrong values](https://embt.atlassian.net/servicedesk/customer/portal/1/RSS-898) _Marked as "Fixed" in RAD Studio 12.2_
    * [RSS-1114 Wrong inline variable evaluation from debugger, if it's declared multiple times](https://embt.atlassian.net/servicedesk/customer/portal/1/RSS-1114) _Marked as "Fixed" in RAD Studio 12.2_ in RSS-898
  * Type Inference:
    * [RSP-23984 In for in loop, the inferred var type for an array of real is what?](https://quality.embarcadero.com/browse/RSP-23984)
    * [RSP-28332 The Windows 64 bit compiler infers inline variables incorrectly](https://quality.embarcadero.com/browse/RSP-28332) _Marked as "As Expected" in RAD Studio 13_ (Hard-cast required for types treated differently by the compiler in 32 and 64 bit)
  * Other:
    * [RSS-2613 Anonymous Method is called differently depending on whether it is declared as an Inline Variable or not](https://embt.atlassian.net/servicedesk/customer/portal/1/RSS-2613)
    * [RSP-25799 TDateTime is wrongly inferred in inline vars](https://quality.embarcadero.com/browse/RSP-25799) 
    * [RSP-44148 Inline variable declarations do not work after a Label](https://quality.embarcadero.com/browse/RSP-44148)
    * [RSP-36150 Memory Leak: Inline interface variables in generic method](https://quality.embarcadero.com/browse/RSP-36150)  _Marked as "Fixed" in RAD Studio 11, Release 2_
    * [RSS-1336 Delphi LSP crashed by inline variable](https://embt.atlassian.net/servicedesk/customer/portal/1/RSS-1336)
* Only sparingly use the new feature `Multi-line string literals` introduced in Delphi 12 due to tooling failures. If the tooling failures take as long as inline-variables, consider this feature as broken for at least the next few years.
  * [RSP-43420 multiline string literal class const breaks syncing between IDE form designer and editor](https://quality.embarcadero.com/browse/RSP-43420)
  * [RSP-43408 Multiline string literal containing reserved word breaks down navigation](https://quality.embarcadero.com/browse/RSP-43408)
  * [RSP-43380 Multiline string literals breaks code formatter](https://quality.embarcadero.com/browse/RSP-43380)
  * [RSS-1146 Code completion affected by Multiline strings](https://embt.atlassian.net/servicedesk/customer/portal/1/RSS-1146) _Marked as "Fixed" in RAD Studio 12.2_

  
## Auto-generated Code Can Be Left As Is
Code that is automatically generated by the IDE does not need to be manually reformatted to match these style guidelines (such as renaming parameter names and manually re-ordering of class methods automatically added to the interface section.)  Auto-generated code is expected to be formatted in a particular fashion and can be left as-is.


## Case Statements
* Be intentional on the use of the `else` clause. Typically, the else clause should be used in the event that the selected expression was not expected. 
 This is easily demonstrated by using an enumerated type in a case statement as in the example below
````delphi
  TMyExampleEnum = (Enum1, Enum2, Enum3);
  ...

  // This is a common implementation for handling the three options currently available
  // This code does not age well when a new TMyExampleEnum value is added at some point in the future:

  case vMyValue of
    Enum1: DoOne();
    Enum2: DoTwo();
    else
      DoThree();
  end;


  // This code is defensive and will alert on a new value:

  case vMyValue of
    Enum1: DoOne();
    Enum2: DoTwo();
    Enum3: DoThree();
    else
      Assert(False, 'Invalid TMyExampleEnum value');
  end;
````

## Code Smell - Very Long Lines
* Wrapping very long lines at an nondescript right margin may signify that refactoring is needed

## Code Smell - Very Long Methods
* Using page-up and page-down in a single method may signify that refactoring is needed

## Composition Over Inheritance
* Favor composition over inheritance when building your classes

## Compound Statements
* Each line should contain at most one statement
````delphi
  // This is technically valid code
  Statement1;  Statement2;

  // Better:
  Statement1;
  Statement2;
````
* Always end a statement with a semicolon.
````delphi
  // this is valid code, but you should always include the final semicolon in a code block
  begin
    Statement1;
    Statement2
  end;

  // Better:
  begin
    Statement1;
    Statement2;
  end;
````

## Const Parameters
* Utilize the `const` reserved word for read-only parameters to allow the compiler to optimize structured and string parameters.


## Exit Usage
* Outside of Guard Clauses, use `Exit` sparingly
* `Guard Clauses` can be used to reduce nesting
````delphi
  // Without guard clause
  function Combine(SomeThing:String; SomeOther:String):String;
  begin

    if (SomeThing <> '') then
    begin
      if (SomeOther <> '') then
      begin
        //combine
        ...
      end
      else
      begin
        Result := SomeThing;
      end
    else
    begin
      Result := SomeOther;
    end;

  end;

  // Guard clauses can reduce complexity
  function Combine(SomeThing:String; SomeOther:String):String;
  begin

    if SomeThing = '' then Exit(SomeOther);
    if SomeOther = '' then Exit(SomeThing);

    //combine
    ...
  end;
````

## Field Access
* Do not access fields directly in code, rather read and write field values utilizing their Property references with the possible exception of inside the parent class constructor.



## Magic Number and Strings Avoided
* Hard coded numbers (other than 0 and 1) and strings should be defined as named constants or resource strings.  (Passwords, cryptographic keys or other credentials should never be embedded in code.)

## Organizing Uses Clause
* The items within a `uses` clause are usually grouped by scope such as listing RTL (System, Platform) units first, and then  System Library (Data, Soap, Xml...), Framework (VCL/FMX), Third Party libraries and components, units shared across projects, and project-specific units listed last.

## Parameterless Method Calls
If a method has no parameters, it is preferred to utilize a parenthesis as in the following example:
````delphi
  if i > 1 then
  begin
    CallSomeMethod();  //parenthesis not required, but recommended
  end
  ...
````

## Minimize Unit Dependencies
* Unless types are referenced in the unit's **Interface** section, always add units to the `uses` clause in the **Implementation** section which helps to improve project build times and minimize circular dependencies.



## Positive Code
* In general, write code to check for the positive case rather than negative
````delphi
  // Negative
  if not Good then
  begin
    DoBad;
  end
  else
  begin
    DoGood;
  end;

  // Positive
  if Good then
  begin
    DoGood;
  end
  else
  begin
    DoBad;
  end;

````

## Test Code Is Production Code
* Code written for Unit, Integration, Performance, Security, and other testing purposes should generally follow all Style Guide rules



## Version Control Notes
* When modifying code that also needs to be refactored, first refactor the code and execute the tests to validate the changes made, commit those refactoring changes and only then proceed to modify the code logic.  **Refactoring-only changes should be separate commits**.  (Note: this same rule applies to reformatting a unit.)
