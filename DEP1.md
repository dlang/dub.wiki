# Sdl based package format draft

## Introduction

The package format is based on the existing [JSON format](http://code.dlang.org/package-format), but used [SDL](http://sdl.ikayzo.org/) instead. The new format has a few key advantages:

 - More concise syntax with less puctuation and less quotation marks
 - Lower nesting levels
 - Supports comments

The plan is to keep full support for the JSON based package description and still use it for machine-to-machine communication, but at the same time add the new format as the preferred way for developers to write.

## Synopsis

Example of a typical `dub.sdl` file directly translated from the [JSON format specification](http://code.dlang.org/package-format):

```
name "myproject"
description "A little web service of mine."
authors "Peter Parker"
homepage "http://myproject.com"
license "GPL v2"
dependency "vibe-d" version=">=0.7.11"
```

## Why SDL

SDL was chosen as the preferred candidate, because it achieves the following goals:

 - Support for unquoted command/key names
 - No root object/table, saving a single level of nesting
 - Natural attribute syntax (e.g. `dependency vibe-d path="../vibe.d"`)
 - Reduces nesting by using multiple tags with the same name (e.g. no "dependencies" table necessary)
 - Supports arbitrary nesting in a way that could be used for natural procedural elements (e.g. `if` or `for`)

The main disadvantage of SDL is it's relatively low use in other projects. However, it can be assumed that most users will have to learn a new language in any case, because they are most probably not fluent with any of the other alternatives either.

Another point that is brought up is that the structure of the package description differs from the JSON based one and thus a separate specification is needed. This is true, but it's also maybe the main selling point for introducing a new format in the first place. The deep nesting occurring in the JSON description can be a major distraction and especially attributes can help a lot to avoid that.

Finally, it has been brought up that SDL's support for date/time fields increases the parser complexity. However, those types are not used by DUB and parsers already exist, so that this doesn't make a difference in practice whatsoever.

## Global commands

SDL has a structure similar to XML using nodes and attributes. The format we describe here uses nodes with a semantic that is close to a procedural command. The order matters and commands can usually occur multiple times. This is in contrast to the JSON based format, where each field name can only occur once.

The globally available commands are:
<table>
  <tr><th>Name</th><th>Arguments</th><th>Description</th></tr>
  <tr><td>name</td><td><code>string</code></td><td>Name of the package, used to uniquely identify the package</td></tr>
  <tr><td>description</td><td><code>string</code></td><td>Brief description of the package</td></tr>
  <tr><td>homepage</td><td><code>string</code></td><td>URL of the project website</td></tr>
  <tr><td>authors</td><td><code>string ...</code></td><td>List of project authors</td></tr>
  <tr><td>copyright</td><td><code>string</code></td><td>Copyright declaration string</td></tr>
  <tr><td>license</td><td><code>string</code></td><td>License(s) under which the project can be used</td></tr>
  <tr><td>subPackage</td><td><code>{ ... }</code></td><td>Defines a new sub-package defined in the same directory as the root project, where each entry is an object of the same format as the global dub.sdl file itself - see the sub package section for more information</td></tr>
  <tr><td>configuration</td><td><code>string { ... }</code></td><td>Defines an explicit build configuration (specified using "--config=...") - see the configurations section for more details
  <tr><td>buildType</td><td><code>string { ... }</code></td><td>Defines or overrides a build type (specified using "--build=...") - see the build settings section for valid contents of T</td></tr>
  <tr><td>x:ddoxFilterArgs</td><td><code>string ...</code></td><td>Specifies a list of command line flags usable for controlling filter behavior for --build=ddox [experimental]</td></tr>
</table>

### Sub packages

A package may contain an arbitrary number of additional publicly visible packages. These packages can be defined using the "subPackage" command of the main dub.sdl file. They can be referenced by concatenating their name with the name of the main package using a colon as a delimiter (i.e. "main-package-name:sub-package-name").

The typical use for this feature is to split up a library into a number of parts without breaking it up into different code repositories or sub directories:

```
name "mylib"
targetType "none"
dependency "mylib:component1" version="~master"
dependency "mylib:component2" version="~master"

subPackage {
	name "component1"
	targetType "library"
	sourcePaths "source/component1"
}

subPackage {
	name "component2"
	targetType "library"
	sourcePaths "source/component2"
}
```

## Build settings

Build settings fields influence the command line options passed to the compiler and linker. All fields are optional.

Platform specific settings are supported through the use of a `platform` attribute. Platform specifications are dash separated lower case platform identifiers, as defined in the D language reference. The order of these suffixes is `os-architecture-compiler`, where any of these parts can be left off. Examples:

```
versions "PrintfDebugging"
dflags platform="dmd" "-vtls"
versions platform="x86_64" "UseAmd64Impl"
libs platform="posix" "ssl" "crypto"
sourceFiles platform="windows-x86_64-dmd" "lib/win32/mylib.lib"
```

Inside of build setting values, it is possible to use variables using dollar notation. `$PACKAGE_DIR` contains the path to the package itself and all other variables are taken from the program environment.

<table>
  <tr><th>Name</th><th>Arguments</th><th>Description</th></tr>
  <tr><td>dependency</td><td><code>string version=string ...</code></td><td>A single dependency - see next section for how version specifications look like</td></tr>
  <tr><td>systemDependencies</td><td><code>string</code></td><td>A textual description of the required system dependencies (external C libraries) required by the package. This will be visible on the registry and will be displayed in case of linker errors.</td></tr>
  <tr><td>targetType</td><td><code>string</code></td><td>Specifies a specific target type - this command does not support platform specifications</td></tr>
  <tr><td>targetName</td><td><code>string</code></td><td>Sets the base name of the output file; type and platform specific pre- and suffixes are added automatically - this command does not support platform specifications</td></tr>
  <tr><td>targetPath</td><td><code>string</code></td><td>The destination path of the output binary - this command does not support platform specifications</td></tr>
  <tr><td>workingDirectory</td><td><code>string</code></td><td>The directory from which the generated executable will be run (defaults to "targetPath") - this command does not support platform specifications</td></tr>
  <tr><td>subConfiguration</td><td><code>string string</code></td><td>Locks the dependency given in the first argument to the configurations given as the second argument - this command does not support platform specifications</td></tr>
  <tr><td>buildRequirements</td><td><code>string[]</code></td><td>List of required settings for the build process. See the build requirements section for details.</td></tr>
  <tr><td>buildOptions</td><td><code>string[]</code></td><td>List of build option identifiers (corresponding to compiler flags) - see the build options section for details.</td></tr>
  <tr><td>dflags</td><td><code>string ...</code></td><td>Additional flags passed to the D compiler - note that these flags are usually specific to the compiler in use, but a set of flags is automatically translated from DMD to the selected compiler</td></tr>
  <tr><td>lflags</td><td><code>string ...</code></td><td>Additional flags passed to the linker - note that these flags are usually specific to the linker in use</td></tr>
  <tr><td>libs</td><td><code>string ...</code></td><td>A list of external library names - depending on the compiler, these will be converted to the proper linker flag (e.g. "ssl" might get translated to "-L-lssl")</td></tr>
  <tr><td>sourceFiles</td><td><code>string ...</code></td><td>Additional files passed to the compiler - can be useful to add certain configuration dependent source files that are not contained in the general source folder</td></tr>
  <tr><td>sourcePaths</td><td><code>string ...</code></td><td>Allows to customize the path where to look for source files (any folder "source" or "src" is automatically used as a source path if no sourcePaths field is given) - note that you usually also need to define "importPaths" as "sourcePaths" don't influence those</td></tr>
  <tr><td>excludedSourceFiles</td><td><code>string ...</code></td><td>Files that should be removed for the set of already added source files (takes precedence over "sourceFiles" and "sourcePaths")</td></tr>
  <tr><td>mainSourceFile</td><td><code>string</code></td><td>Determines the file that contains the main() function. This field can be used by dub to exclude this file in situations where a different main function is defined (e.g. for "dub test") - this field does not support platform suffixes</td></tr>
  <tr><td>copyFiles</td><td><code>string ...</code></td><td>Files that are copied to the applications directory - typically these are DLLs on Windows</td></tr>
  <tr><td>versions</td><td><code>string ...</code></td><td>A list of D versions to be defined during compilation
  <tr><td>importPaths</td><td><code>string ...</code></td><td>Additional import paths to search for D modules (the soruce/ folder is used by default as a source folder, if it exists)</td></tr>
  <tr><td>stringImportPaths</td><td><code>string ...</code></td><td>Additional import paths to search for string imports/views (the views/ folder is used by default as a string import folder, if it exists)</td></tr>
  <tr><td>preGenerateCommands</td><td><code>string ...</code></td><td>A list of shell commands that is executed before project generation is started</td></tr>
  <tr><td>postGenerateCommands</td><td><code>string ...</code></td><td>A list of shell commands that is executed after project generation is finished</td></tr>
  <tr><td>preBuildCommands</td><td><code>string ...</code></td><td>A list of shell commands that is executed always before the project is built</td></tr>
  <tr><td>postBuildCommands</td><td><code>string ...</code></td><td>A list of shell commands that is executed always after the project is built</td></tr>
  <tr><td>buildRequirements</td><td><code>string ...</code></td><td>List of required settings for the build process. See the build requirements section for details.</td></tr>
</table>

### Version specifications

Some examples of typical simple version specifications:

 - Require a certain version: "==1.3.0"
 - Require a minimum version: ">=1.3.0"
 - Require a version range: ">=1.3.0 <=1.3.4"
 - Use the GIT master branch: "~master"

Numbered versions are formatted and compared according to the SemVer specification.

In addition to the version, additional fields can be added to further control how a dependency is being searched or used:

 - Use a folder to source a package from: `dependency "somedep" version="~master" path="path/to/package"`
 - Indicate an optional dependency, so that it is used only if it is already installed: `depdendency "somedep" version="~master" optional=true` [work in progress]

### Target types

The following values are recognized for the "targetType" field:
<table>
  <tr><th>Value</th><th>Description</th></tr>
  <tr><td>"autodetect"</td><td>Automatically detects the target type. This is the default global value and causes dub to try and generate "application" and "library" configurations. Use of other values limits the auto-generated configurations to either of the two. This value is not allowed inside of a configuration block.</td></tr>
  <tr><td>"none"</td><td>Does not generate an output file. This is useful for packages that are supposed to drag in other packages using its "dependencies" field.</td></tr>
  <tr><td>"executable"</td><td>Generates an executable binary</td></tr>
  <tr><td>"library"</td><td>Specifies that the package is to be used as a library, without limiting the actual type of library. This should be the default for most libraries.</td></tr>
  <tr><td>"sourceLibrary"</td><td>This target type does not generate a binary, but rather forces dub to add all source files directly to the same compiler invocation as the dependent project.</td></tr>
  <tr><td>"staticLibrary"</td><td>Forces output as a static library container.</td></tr>
  <tr><td>"dynamicLibrary"</td><td>Forces output as a dynamic/shared library.</td></tr>
</table>

### Build requirements

The following values are recognized as array items in the `buildRequirements` field:

<table>
  <tr><th>Value</th><th>Description</th></tr>
  <tr><td>"allowWarnings"</td><td>Warnings do not abort compilation</td></tr>
  <tr><td>"silenceWarnings"</td><td>Don't show warnings</td></tr>
  <tr><td>"disallowDeprecations"</td><td>Using deprecated features aborts compilation</td></tr>
  <tr><td>"silenceDeprecations"</td><td>Don't show deprecation warnings</td></tr>
  <tr><td>"disallowInlining"</td><td>Avoid function inlining, even in release builds</td></tr>
  <tr><td>"disallowOptimization"</td><td>Avoid optimizations, even in release builds</td></tr>
  <tr><td>"requireBoundsCheck"</td><td>Always perform bounds checks</td></tr>
  <tr><td>"requireContracts"</td><td>Leave assertions and contracts enabled in release builds</td></tr>
  <tr><td>"noDefaultFlags"</td><td>Does not emit any of the default build flags (e.g. -debug, -unittest, -w, -property), but still emits import folder flags and version flags (This flag should never be used for released packages and is indended purely as a development/debugging tool)</td></tr>
</table>

## Configurations

In addition to platform specific build settings, it is possible to define build configurations. Build configurations add or override build settings to the global ones. To choose a configuration, use dub --config=<name>. By default, the first configuration that matches the target type and build platform is selected automatically. The configurations are defined by adding a "configurations" field.

If no configurations are specified, dub automatically tries to detect the two default configurations "application" and "library". The "application" configuration is only added if at least one of the following files is found: source/app.d, source/<package name>.d, src/app.d, src/<package name>.d. Those files are expected to contain only the application entry point (usually main()) and are only added to the "application" configuration.

The following example defines "metro-app" and "desktop-app" configurations that are only available on Windows and a "glut-app" configuration that is available on all platforms.

```
...
name "somepackage"

configuration "metro-app" {
	targetType "executable"
	platforms "windows"
	versions "MetroApp"
	libs "d3d11"
}

configuration "desktop-app" {
	targetType "executable"
	platforms "windows"
	versions "DesktopApp"
	libs "d3d9"
}

configuration "glut-app" {
	targetType "executable"
	versions "GlutApp"
}
```

You can choose a specific configuration for certain dependencies by using the "subConfigurations" field:

```
...
dependency "somepackage" version=">=1.0.0"
subConfiguration "somepackage" "glut-app"
```

If no configuration is specified for a package, the first one that matches the current platform is chosen (see the "platforms" field below).

### Configuration block specific commands

In addition to the usual build settings, the following fields are recognized inside of a configuration block:

<table>
  <tr><th>Name</th><th>Arguments</th><th>Description</th></tr>
  <tr><td>name [required]</td><td><code>string</code></td><td>Name of the configuration</td></tr>
  <tr><td>platforms</td><td><code>string ...</code></td><td>A list of platform suffixes (as used for the build settings) to limit on which platforms the configuration applies</td></tr>
</table>