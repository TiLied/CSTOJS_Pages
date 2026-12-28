# translate subcommand

---

cstojs-cli translate -h

```bash
Description:
  Translate specified files in the --project file.

Usage:
  cstojs-cli translate [options]

Options:
  -p, --project <path>                Path to the project file. 
                                      Note: The name of the file can be anything as long as the file ends with xml and 
                                      follows structure `<ProjectOptions>...</ProjectOptions>`. [default: 
                                      ./cstojs_options.xml]
  -dd, --different-dll <path-to-dll>  Translate using a different CSharpToJavaScript.dll.
                                      Note: This option is only useful for debugging/testing upcoming CSharpToJavaScript 
                                      versions, it is not intended for older CSharpToJavaScript versions. 
                                      Note: To make it work properly, the option 'CustomPathToDLLs' in the --project file 
                                      needs to be specified for that DLL.
                                      Also, it is slower because of reflection.
  -?, -h, --help                      Show help and usage information
  --disable-console-output            Self-explanatory, Disable Console Output.
  --disable-console-colors            Self-explanatory, Disable Console Colors.
```

Translates specified files in the project file. 

Optionally, a path to a different project file can be specified.

## Example

---

'cstojs_options.xml':

```xml
<ProjectOptions>
  <Output Folder="./Output" />
  <File Source="./Program.cs" />
</ProjectOptions>
```

```bash
cstojs-cli translate
```

"Program.js" will be in an "Output" folder. 
