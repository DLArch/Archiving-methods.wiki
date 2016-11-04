If you want to develop methods, you need to follow some rules:

* DLL

1. You need make class with constructor:
```CSHARP
using System;
namespace Method
{
    public class Method
    {
        /// <summary>
        /// If Zip true, we need to call zip algorithm else unzip.
        /// </summary>
        /// <param name="Path"> Path - Path to file. </param>
        /// <param name="Zip"> Show operation. True = zip. </param>
        public Method(ref string Path, bool Zip)
        {
            ;
        }
    }
}
```
2. 
2. 