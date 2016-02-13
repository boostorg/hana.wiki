Hana demands a fairly high compliance of the C++ compiler and standard C++
library to the C++14 standard. Not all platforms support that natively, yet.
On platforms providing full C++14 support, working with Hana is easy. On other
platforms, you might have to jump through some hoops to get it working.

In general, the recommended compiler on any platform is Clang in its most
recent stable version. However, compiler developers and package maintainers
are currently making fast progress on C++14 standard compliance. So, check
your system package manager for updates.

The following table gives an overview on confirmed successful builds of Hana.
If your system doesn't provide these versions, refer to the notes below.

| Compiler / Standard library | Linux         | MacOS         | Windows        | Cygwin | MSYS2 / MinGW64       | Notes                     |
| --------------------------- | :-----------: | :-----------: | :------------: | :----: | :-----------: |---------------------------|
| GCC / any                   |       -       |       -       |       -        |    -   |       -       | see comment below             |
| Clang / libc++              |     3.5.0     |     3.5.0     |       -        |    -   |       -       | `clang -stdlib=libc++`    |
| Clang / libstdc++           | 3.5.0 / 5.1.0 |       -       |       -        |    -   | 3.7.0 / 5.2.0 | `clang -stdlib=libstdc++` |
| Clang-cl / MSVC's std lib   |       -       |       -       | 3.7.0 / VS2015 |    -   |       -       | Modified Clang for MSVC   |
| MSVC / MSVC's std lib       |       -       |       -       |       -        |    -   |       -       | see comment below         |
| Intel C++                   |       -       |       -       |       -        |    -   |       -       | see comment below         |

_Comment on GCC_: While GCC is advertised as being a full C++14 compiler, its
support for C++14 is in fact very buggy. Hence, it is currently not capable of
compiling Hana. Here is a (probably non-exhaustive) list of bugs preventing
Hana to work on GCC:
- [ ] https://gcc.gnu.org/bugzilla/show_bug.cgi?id=67364
- [ ] https://gcc.gnu.org/bugzilla/show_bug.cgi?id=68754
- [ ] https://gcc.gnu.org/bugzilla/show_bug.cgi?id=67164
- [ ] https://gcc.gnu.org/bugzilla/show_bug.cgi?id=69059
- [ ] https://gcc.gnu.org/bugzilla/show_bug.cgi?id=69060

_Comment on native MSVC and Intel C++ compilers_: Currently, both lack at least support
of C++14 variable templates
[N3651](http://en.cppreference.com/w/cpp/language/variable_template), one of the
fundamental C++14 features Hana builds upon. Due to the prolonged update cycles,
short term support for these compilers is rather unlikely. However, see below for an
alternative in conjunction of MSVC using LLVM/Clang-cl.

When building Hana fails on your system, you may have encountered a problem
which you haven't been aware of, yet. The C++ standard specifies compiler
requirements and a Standard C++ Library. Both have to meet the C++14 standard
to enable Hana's full functionality. Although compilers typically ship with a
specific Standard C++ Library, your system may use a different setup by default.
In particular, when using Clang, there are at least two possibilities of
standard library: Clang's own libc++ and GNU's libstdc++. On OS X, the default
since Mavericks is to use libc++. On Linux, however, the default is typically
to use the libstdc++ provided with the native installation of GCC. On Windows,
Clang could use the standard library provided with MSVC.

On all systems, building the examples and running the tests will require CMake.


### Linux
Recently updated distributions should natively provide a working setup of Clang.
Linux enterprise solutions might rely on some older versions due to the ensured
long-term support. Check your system with `clang++ -v`, and, if necessary, try
to find a repository for your distribution which provides versions as given in
the table above.

With Clang you may choose which Standard C++ Library you want to link against
using the compiler flag `-stdlib=libc++` for Clang's own or `-stdlib=libstdc++`
for the one provided by GCC. When this flag is not given, you typically are
implicitly choosing `libstdc++`.


### OS X
To be done


### Windows
On Windows, the situation is a bit tricky since Microsoft's native compiler,
MSVC, does not yet meet the required standard conformance. However, there are
several possible solutions:

1. __Install Clang with Visual Studio integration__

    This is a special pre-built binary, intended as a drop-in replacement for
    MSVC with integration into Visual Studio. This compiler will use the
    standard library normally provided with MSVC. This is confirmed to build
    Hana successfully. See http://llvm.org/releases/download.html for stable
    releases and http://llvm.org/builds for snapshot releases and the Visual
    Studio 2015 integration.

2. __Use Clang/C2 from Visual Studio 2015 Update 1 or newer__

    In it's recent update of Visual Studio 2015, Microsoft added a special
    Clang frontend to work with its new compiler backend C2. See [Microsoft's
    Developer Blog Post](http://blogs.msdn.com/b/vcblog/archive/2015/12/04/introducing-clang-with-microsoft-codegen-in-vs-2015-update-1.aspx) for more information.
    However, this is not yet tested with Hana, since there appear to be some issues with CMake to play nice with this configuration. You may give it a try, but make sure to use the latest updates from Microsoft.

3. __Install MinGW64__ and the packages for Clang

    They are confirmed to work. See http://sourceforge.net/projects/mingw-w64
    for an installer of one of many distributions.

4. __Install Cygwin64__ along with the packages for Clang

    Unfortunately, there is only limited support since the Clang-provided libc++
    is not compilable, yet. See https://www.cygwin.com for the installer.

If you are an experienced Visual Studio programmer, then option 1 would be
recommended. Users more inclined to Linux environments should choose MinGW64.

With Cygwin or MinGW64, the above comments for Linux regarding Clang and the
choice of a standard library apply.

A particular problem of Clang on Windows using Cygwin and MinGW is C++
exception handling. Since both compilers are originally developed for Linux,
they are ported to the Windows platform and try to integrate into Windows
exception handling. If you encounter linker errors containing missing symbols
like `__gxx_personality_v0` or `__gxx_personality_seh0`, try to compile without
exceptions using the compiler flag `-fno-exceptions`.
A similar problem may arise due to thread support being enabled in the GCC library.
In that case, try adding `-pthread` to enable linking with POSIX thread support.


### Other systems (Android, iOS, ...)
There are no reports yet about builds of Hana on other systems. However, for Android
and iOS you might want to take a look at MSVC using Clang/C2, which is intended to 
provide cross-platform support for those systems. But this is not yet tested with Hana.

Please give it a try and report success or failure by raising an issue at
http://github.org/boostorg/hana.