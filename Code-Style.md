```cpp
#pragma once
// header files
namespace SampleNameSpace
{
    class ClassName
    {
    public:
        int publicMember;

    private:
        void privateFunction(int parameter);

        int m_privateMember;
    };
}

// cpp files

namespace SampleNameSpace
{
    void ClassName::privateFunction(int prameter)
    {
        if(parameter)
        {
            // multi or single line
        }
        else
        {
            // multi or single line
        }

        for(int i = 0; i < parameter;i++)
        {
            
        }

        // also possible if braces are not needed but please leave an empty line before the next line for readability
        if(parameter)
            ;
        else
            ;

        for(int i = 0; i < parameter;i++)
            ;

        // AGAIN please leave an empty line after the last non-braces if/else/else if (refactored command lol)
    }
}
```
1. Avoid header-only classes unless it's super small.
2. Header files are `.hpp`.
3. Source files are `.cpp`.
4. `using namespace` only in `.cpp` files and after all the `#include` (Obvious but just a reminder).
5. Don't `using namespace` for the namespace of the class you are writing its functions in the `.cpp` please.
6. `#pragma once` not `#ifndef/#define/#endif`.