This document lays out the styles to be used when contributing to this project. Pull requests must adhere to these styles or they will not be accepted.<br>

# Variable Naming
Member variables must be prefixed with `m_`<br>
Static member variables must be prefixed with `s_`<br>
Local static member variables must be prefixed with `s`<br>
Pointer variables must be prefixed with `p`<br>
Reference variables must be prefixed with `r`<br>

A member variable of type reference should have the prefix `m_rName`<br>
A member variable of type pointer should have the prefix `m_pName`<br>

The first letter of all variable names should be lowercase, and any subsequent words in the name should have a capitalised first letter (Cammel case) e.g. `firstSecondThird`<br>

Boolean variables should be prefixed with `is` or `can`, which ever makes the most sense<br>

# Function Naming
Function names should have all words capitalised e.g. `FirstSecondThird()`<br>

# Other Misc Naming
Interface names should be prefixed with `I` e.g. `ITokeniser`<br>
Class names should be prefixed with `C` e.g. `CTokeniser`<br>
Struct names should be prefixed with `S`<br>
Enum names should be prefixed with `E`<br>
Aliase names should be prefixed with `T`<br>
Pointer aliases/types should end with the suffic `Ptr` e.g. `TLogManangerPtr`

# Line Length
Try to maintain reasonable line length, if a line becomes too long but the expression can't be split into const variables and re-combined you should break the expression onto a new line at a reasonable point and increase its indentation level, subsequent breaks need not increase indentation again except for readability (at the writer's discretion) e.g.<br>
`if ((condition1 && condition2) && (condition3 || condition4) || (condition5 || condition6))`<br>
should become<br>
```cpp
if ((condition1 && condition2)
   && (condition3 || condition4)
   || (condition5 || condition6))`
```
You should apply these rules similarly to function calls, though if a function call becomes sufficiently long, the parameters should be turned into a struct.

The maximum line length is 80 characters.

# Indentation
New scopes must always have their indent level increased.<br>
All whitespace should consist of spaces.<br>
All indent level are **4 spaces**.<br>

# Curly Brackets
Curly brackets should always be on new lines with 2 exceptions:<br>
1. Very short function implementations in header files.<br>
2. Switch case statements should be of the form:<br>
```cpp
switch (value):
{
case (case1):
{
   action;
   break;
}
case (case2): [[fallthrough]];
case (case3):
{
   action;
}
default:
{
   action;
}
}
```

# Namespaces
Nested namespaces should be concatenated as far as possible e.g.
```cpp
namespace Outer
{
    namespace Inner
    {
        namespace Details
        {
            void foo();
        }
    }
}
```
should be

```cpp
namespace Outer::Inner::Details
{
    void foo();
}
```
with the exception of non empty namespaces or namespaces with multiple child namespaces inside:
```cpp
namespace Outer
{
    namespace Inner1
    {
        void Foo();
        namespace Sub1
        {
            ...
        }
    }

    namespace Inner2::Sub2
    {
        ...
    }
}
```

# Include Ordering
The includes at the top of header files should be ordered and spaced as such<br>
```cpp
#include "header for this cpp.h"

#include "headers from this project.h"         // for <list of Struct/Class/Enum/Macro in this header that we are including this header for>

#include <external project library headers.h>  // for <list of Struct/Class/Enum/Macro in this header that we are including this header for>

#include <standard library headers>            // for <list of Struct/Class/Enum/Macro in this header that we are including this header for>
```
External project library headers refers to headers from other libraries in the solution <br>
Any section with more than one include should be in alphabetical order.<br>
Each include should be followed by a comment with a list objects the header was included for e.g. `<ITokeniser.h> // for ITokensier`<br>
All of these comments should be spaced to align using **space** characters<br>

# Macros
Macro definitions should be placed immediately after includes<br>
if a `#define` has a matching `#undef`, the undef should comment the defintion being removed as such:<br>
```cpp
#define MACRO
    code
#undef // ~MACRO
```
Similar rules apply to namespaces

# Forward Declarations
Forward declarations should be placed immediately after macros.<br>
If the forward declaration requires namespaces they should be on a single line e.g.
```cpp
namespace a { namespace b { struct SExample; }}
```

# Constructors
If you have more than one member initialiser on a constructor, they should be placed on independent lines for readability:<br>
```cpp
Class(int var1, int var2, int var3)
    : m_mem1(var1)
    , m_mem2(var2)
    , m_mem3(var3)
{
}
```

# Auto Usage
Usage of the `auto` keyword should be avoided unless strictly necessary or otherwise unreasonable e.g. structured bindings. (note almost anywhere a type is unreasonably long can be addressed with an alias)