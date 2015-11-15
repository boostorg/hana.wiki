## Building and running the tests from the command line on Windows

For a 32bit Debug build:

```shell
cd hana
mkdir build_Win32
cmake .. -TLLVM-vs2014 -G"Visual Studio 14 2015"
"C:\Program Files (x86)\MSBuild\14.0\Bin\MSBuild.exe" Boost.Hana.sln /p:Configuration=Debug /p:Platform=Win32
"C:\Program Files (x86)\MSBuild\14.0\Bin\MSBuild.exe" RUN_TESTS.vcxproj /p:Configuration=Debug /p:Platform=Win32
```


For a 64bit Release build using a less verbose output comparable to the amount of cmake/make (`/v:m /nologo`) and all available processors for multiple build threads (`/m`), and omitted warnings about compiler arguments not being used by clang-cl (`-Qunused-arguments`):


```shell
cd hana
mkdir build_Win64
cmake .. -TLLVM-vs2014 -G"Visual Studio 14 2015 Win64"  -DCMAKE_CXX_FLAGS="-Qunused-arguments"
"C:\Program Files (x86)\MSBuild\14.0\Bin\MSBuild.exe" Boost.Hana.sln /p:Configuration=Release /p:Platform=x64 /v:m /m /nologo
"C:\Program Files (x86)\MSBuild\14.0\Bin\MSBuild.exe" RUN_TESTS.vcxproj /p:Configuration=Release /p:Platform=x64
```

Note the difference for the invokation of cmake and MSBuild in the platform tag, and, yes, the LLVM-vs2014 is correct although being for VS 2015. Also note, I didn't test with the other boost libraries.

For a Hana build and test run, I highly recommend the use of the command line. Due to the close to 1000 test cases (and probably growing), MSVC (the IDE) is rather slow with all those background indexing processes. Unlike mentioned in quite a few other howtos, it is not necessary to run the above command from a command line invoked from within Visual Studio. The regular cmd.exe is absolutely sufficient.

There also seems to be a chance in generating a build for ARM (replace Win64 with ARM in the above example), since being available as cmake generator. But this has not been tested yet.