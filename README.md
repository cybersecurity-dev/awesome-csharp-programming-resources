<div align="center">
    <p align="center">
        <a href="https://github.com/cybersecurity-dev/awesome-csharp-programming-language">
          <img width="5%" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/CSharp.svg" />
        </a>
    </p>

```mermaid
timeline
    title C# Programming Language Timeline

    1999 : Microsoft begins developing C#
         : Project initially named Cool
         : Led by Anders Hejlsberg

    2000 : C# publicly announced
         : Designed for the Microsoft .NET platform

    2002 : C# 1.0 released
         : Classes, interfaces, properties, events, and delegates
         : Released with .NET Framework 1.0

    2005 : C# 2.0 released
         : Generics
         : Nullable value types
         : Anonymous methods and iterators

    2007 : C# 3.0 released
         : LINQ
         : Lambda expressions
         : Extension methods and anonymous types

    2010 : C# 4.0 released
         : Dynamic binding
         : Named and optional arguments
         : Improved COM interoperability

    2012 : C# 5.0 released
         : Async and await
         : Caller information attributes

    2015 : C# 6.0 released
         : String interpolation
         : Null-conditional operators
         : Expression-bodied members

    2017 : C# 7.0 released
         : Tuples and deconstruction
         : Pattern matching
         : Local functions

    2019 : C# 8.0 released
         : Nullable reference types
         : Asynchronous streams
         : Default interface methods

    2020 : C# 9.0 released
         : Record types
         : Init-only properties
         : Top-level statements

    2021 : C# 10 released
         : Global using directives
         : File-scoped namespaces
         : Record structures

    2022 : C# 11 released
         : Required members
         : Raw string literals
         : Generic math support

    2023 : C# 12 released
         : Primary constructors
         : Collection expressions
         : Inline arrays

    2024 : C# 13 released
         : Params collections
         : New lock type and semantics
         : Improved ref struct support

    2025 : C# 14 released
         : Extension members
         : Null-conditional assignment
         : Field-backed properties
```

# **`Awesome`** C# Programming Resources [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
</div>

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://youtube.com/playlist?list=PL9V4Zu3RroiWunx1SLqqxg3r-GPrNepeX&si=UaBDdIUmwsR9mgK8) 
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/r/csharp/)

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefence"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
</p>

```mermaid
flowchart LR
    SOURCE["C# Source Code<br/>.cs files"]
    PROJECT["Project Configuration<br/>.csproj"]
    PACKAGES["NuGet Packages"]

    SOURCE --> BUILD["dotnet build"]
    PROJECT --> BUILD
    PACKAGES --> RESTORE["Package Restore"]
    RESTORE --> BUILD

    BUILD --> ROSLYN["Roslyn C# Compiler"]

    ROSLYN --> CHECK{"Compilation<br/>successful?"}

    CHECK -->|"No"| ERRORS["Syntax,<br/>type or<br/>reference errors"]
    ERRORS --> SOURCE

    CHECK -->|"Yes"| ASSEMBLY["Managed<br/>Assembly<br/>EXE or DLL"]

    ASSEMBLY --> IL["Common<br/>Intermediate<br/>Language"]
    ASSEMBLY --> META["Type<br/>Metadata"]
    ASSEMBLY --> MANIFEST["Assembly<br/>Manifest"]

    IL --> HOST[".NET Host"]
    META --> CLR["Common<br/>Language<br/>Runtime"]
    MANIFEST --> CLR
    HOST --> CLR

    CLR --> LOAD["Assembly Loading"]
    LOAD --> VERIFY["Type and<br/>Safety Checks"]
    VERIFY --> JIT["JIT<br/>Compilation"]
    JIT --> MACHINE["Native<br/>Machine Code"]
    MACHINE --> CPU["CPU<br/>Execution"]

    CLR --> GC["Garbage<br/>Collection"]
    CLR --> EXCEPT["Exception<br/>Handling"]
    CLR --> THREAD["Thread and<br/>Task Management"]

    GC -.-> MACHINE
    EXCEPT -.-> MACHINE
    THREAD -.-> MACHINE

    classDef source fill:#e3f2fd,color:#111,stroke:#1e88e5
    classDef compiler fill:#e8f5e9,color:#111,stroke:#43a047
    classDef decision fill:#fff3e0,color:#111,stroke:#fb8c00,stroke-width:2px
    classDef assembly fill:#f3e5f5,color:#111,stroke:#8e24aa
    classDef runtime fill:#e0f7fa,color:#111,stroke:#00838f
    classDef error fill:#ffebee,color:#111,stroke:#e53935

    class SOURCE,PROJECT,PACKAGES,RESTORE source
    class BUILD,ROSLYN compiler
    class CHECK decision
    class ASSEMBLY,IL,META,MANIFEST assembly
    class HOST,CLR,LOAD,VERIFY,JIT,MACHINE,CPU,GC,EXCEPT,THREAD runtime
    class ERRORS error
```

## 📖 Contents
- [Books](#books)
- [Videos](#videos)
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

##

### Books

### Videos
- [Everything You Need to Know About the Latest in C#](https://youtu.be/jRJa83DeOd8?si=3rWZ-7x3rYqVePnU)
 
##

### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-csharp-programming-resources/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-c-programming-resources-)
