https://spring.io/tools/sts/all

Current Version: 3.9.3

1. Package to hierarchy
1. Project Sets
1. Line Number (x)
1. Hot Key change (x)
   - Ctrl+Space to Alt+/
   - Disband Ctrl+Space
1. Change Code Formatter - Preference -> Java -> Code Style -> Formatter -> Import -> "SeanPan-eclipse-format.xml"
1. Add Templates - Preferences -> Java -> Editor -> Templates -> "SeanPan-eclipse-code-template.xml"
1. Change Xml Format - Preferences -> XML -> Xml Files -> Editor
   - line width -> 999
   - format comments -> unchecked
1. UTF-8 - Preference -> General -> Workspace -> UTF-8
1. Refactor
   - rename field - getter setter
   - rename Class - var names
   - rename package - sub package
1. toString Style
   - Limit number of items - 100
1. [Font](https://blog.csdn.net/myliveisend/article/details/44751423) - Preference -> Appearance -> Colors and Fonts -> Basic -> Text Font -> Courier New

## plugins
 - Cucumber - https://cucumber.io/cucumber-eclipse/update-site

## Solution for organized imports (x)

here is how you can fix that issue:

go to the Preferences -> General -> Keys
press Filters... and de-select Filter uncategorized commands
look for the command Go To Symbol in File and select that
press unbind and Apply and Close
Then you get the organize imports keyboard shortcut back
