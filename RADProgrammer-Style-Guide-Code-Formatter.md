* Utilize the **RAD Studio** source code formatter to help enforce a specific set of rules for enhanced clarity
* Automatically format the currently selected text, the current file, or all units in the current project
* A customized profile configuration file is available for download from GitHub
* _More info:_ [Embarcadero docwiki page](http://docwiki.embarcadero.com/RADStudio/en/Source_Code_Formatter)

## Many configurable options are available in five main areas
* [Indentation](RADProgrammer-Style-Guide-Indentation)
* [Spacing](RADProgrammer-Style-Guide-Spacing)
* [Line breaks](RADProgrammer-Style-Guide-LineBreaks)
* [Capitalization](RADProgrammer-Style-Guide-Capitalization)
* [Alignment](RADProgrammer-Style-Guide-Alignment)
* _More info:_ [Embarcadero docwiki page](http://docwiki.embarcadero.com/RADStudio/en/Formatter_Options)

## IDE formatting feature introduced in Delphi 2010
  * Handled by `Bin\Embarcadero.Modeling.Formatter.dll`
  * _More info:_ [Embarcadero docwiki page](http://docwiki.embarcadero.com/RADStudio/Sydney/Integrated_Formatter)

## The formatting feature was greatly expanded in Delphi XE
  * **Formatting profiles** introduced to Load/Save/Restore configuration files
    * User code formatting profiles are stored in `%AppData%\Embarcadero\BDS\{version}`
    * Default profiles are stored in `\Program Files (x86)\Embarcadero\Studio\{version}\bin\config`
    * XML configurations stored as `Formatter_*.config`
    * _More info:_ [Embarcadero docwiki page](http://docwiki.embarcadero.com/RADStudio/en/Profiles_and_Status)
  * New option added to format all units of the current project

## Standalone formatter available for command-line usage
  * Utility: `bin\formatter.exe`
  * Can format a single file or use wildcard options to format all files recursively in the directory and all subdirectories
  * _More info:_ [Embarcadero docwiki page](http://docwiki.embarcadero.com/RADStudio/en/Formatter.EXE,_the_Command_Line_Formatter)

