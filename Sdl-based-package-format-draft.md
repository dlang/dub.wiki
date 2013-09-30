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

## Global commands

SDL has a structure similar to XML using nodes and attributes. The format we describe here uses nodes with a semantic that is close to a procedural command. The order matters and commands can usually occur multiple times. This is in contrast to the JSON based format, where each field name can only occur once.

The globally available commands are:
<table>
  <tr><th>Name</th><th>Arguments</th><th>Description</th></tr>
  <tr><td>name</td><td><code>string</code></td><td>Name of the package, used to uniquely identify the package</td></tr>
  <tr><td>description</td><td><code>string</code></td><td>Brief description of the package</td></tr>
  <tr><td>homepage</td><td><code>string</code></td><td>URL of the project website</td></tr>
  <tr><td>authors</td><td><code>string, ...</code></td><td>List of project authors</td></tr>
  <tr><td>copyright</td><td><code>string</code></td><td>Copyright declaration string</td></tr>
  <tr><td>license</td><td><code>string</code></td><td>License(s) under which the project can be used</td></tr>
  <tr><td>subPackage</td><td><code>{ ... }</code></td><td>Defines a new sub-package defined in the same directory as the root project, where each entry is an object of the same format as the global dub.sdl file itself - see the sub package section for more information</td></tr>
  <tr><td>configuration</td><td><code>{ ... }</code></td><td>Defines an explicit build configuration (specified using "--config=...") - see the configurations section for more details
  <tr><td>buildType</td><td><code>{ ... }</code></td><td>Defines or overrides a build type (specified using "--build=...") - see the build settings section for valid contents of T</td></tr>
  <tr><td>x:ddoxFilterArgs</td><td><code>string, ...</code></td><td>Specifies a list of command line flags usable for controlling filter behavior for --build=ddox [experimental]</td></tr>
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

... TODO ...