If you want to develop methods, you need to follow some rules:

* DLL

1. You need make class with constructor:
```CSHARP
using System;
namespace Method
{
    public class Method
    {
        ///
        /// If Zip true, we need to call zip algorithm else unzip
        /// Path - Path to file.
        ///
        public Method(ref string Path, bool Zip)
        {
            ;
        }
    }
}
```
2. 
2. 