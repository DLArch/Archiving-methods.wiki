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
        /// <param name="InputFileStream"> File stream with data </param>
        /// <param name="OutputFileStream"> Clear stream for compressed/decompressed data </param>
        /// <param name="ZipFlag"> Flag of method. If ZipFlag = true then need to call zip method </param>
        public Method(System.IO.Stream InputFileStream, System.IO.Stream OutputFileStream, bool ZipFlag)
        {
            this.BinFileReader = new System.IO.BinaryReader(InputFileStream);
            this.BinFileWriter = new System.IO.BinaryWriter(OutputFileStream);

            if (ZipFlag)
            {
                Compress();
            }
            else
            {
                DeCompress();
            }
        }
        private void Compress()
        {
            ;
        }
        private void DeCompress()
        {
            for (; this.BinFileReader.BaseStream.Position < this.BinFileReader.BaseStream.Length;)
            {
                this.BinFileWriter.Write(this.BinFileReader.ReadByte());
            }
        }
        private System.IO.BinaryReader BinFileReader
        {
            get;
            set;
        }
        private System.IO.BinaryWriter BinFileWriter
        {
            get;
            set;
        }
    }
}

```