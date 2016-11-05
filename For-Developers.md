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
        /// Constructor for methods
        /// If Zip true then we need to call zip algorithm else unzip.
        /// </summary>
        /// <param name="InputFileStream"> Folder stream with data </param>
        /// <param name="OutputFileStream"> Clear stream for compressed data </param>
        /// <param name="ZipFlag"> Flag of method. If ZipFlag = true then need to call zip method </param>
        public Method(System.IO.Stream InputFileStream, System.IO.Stream OutputFileStream, bool ZipFlag)
        {
            System.IO.BinaryReader BinFileReader = new System.IO.BinaryReader(InputFileStream);
            System.IO.BinaryWriter BinFileWriter = new System.IO.BinaryWriter(OutputFileStream);
        }
    }
}
```