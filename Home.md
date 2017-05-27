# Welcome to the RAMLTools wiki

## Project Goals

This project is an attempt to create a set of tools which can be relied upon at any given point in time to provide the following set of services for those working with RAML 1 ( and 2 and 3 ).  The tooling is a mix of JS/TS/C# using VSCode and VS2017.


1. To use the official RAML 1 Parser to validate YAML RAML sources and to generate a Json model. 

2. To use those tools from NPM which are reliable to generate artefacts such as HTML, MD etc.  Code generation with RAML and the tools available seems to be harder than it should be.

3. To build upon the .NET code in a variety of Github repos ( mulesoft / mulesoft-labs / raml.org ) to take the output of item 1. above and generate a variety of artefacts, principally C# and TS clients and server code.  These tools will use T4 as the engine to accomplish this.


## Component Projects


This repo comprises the following VSCode and VS2017 projects:

1. RAML 1 Parser

    An NPM / Yarn based project which uses the available JS parser packages to load and validate a RAML 1 document and emit a Json graph which is then used as input to some of the tools below. 

2. RAML Document 1

    A .NET Standard project based upon the following tracked Mulesoft/raml.org project [raml-dotnet-parser-2](https://github.com/raml-org/raml-dotnet-parser-2)


3. RAML Document 2

    A .NET Standard project based upon a portion of the following tracked Mulesoft project [raml-dotnetcore-apiexplorer](https://github.com/mulesoft-labs/raml-dotnetcore-apiexplorer/tree/master/RAML.NetCoreApiExplorer/src/RAML.Parser.Expressions)

