
# Foreword

[Vid Extensioni KIT](https://github.com/henrikmk/VID-Extension-Kit) (VEK in Short) is the creation of Henrik Mikael Kristensen to extend and improve [VID](http://www.rebol.com/docs/easy-vid.html), the _Video Interface Dialect_ at the core of [Rebol2](http://www.rebol.com/) programming language. VID is used to create a set of graphical object using the Rebol2 [View engine](http://www.rebol.com/docs/view-system.html)

You can read his original introduction [here:](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/DEV---Design-of-Vid-Extension-Kit)

[Here](http://hmkdesign.dk/project.rsp?id=vid-ext-kit&page=info) is the original homepage

# Introduction

The VID Extension Kit offers many extensions and corrections to the Visual Interface Dialect in REBOL 2 to make it easier to work with in larger programs. It adds features to simplify trivial work, like resizing or attaching scrollers to lists. Having already been tested in a larger application, it has proven that it offers significant code size reduction for layouts and management of those layouts.

Note that this project will not run on REBOL 3.

This project supersedes LIST-VIEW.

Some Features
* Fully automatic resizing and face alignment
* Extensions to the dialect for face alignment, resizing, default values
* Tab Navigation
* Many new face navigation and handling functions: Find the next or previous face, get the deepest face in a hierarchy, etc.
* Many new styles, including balancers, resizers, various lists, purpose-named styles, like OK-BUTTON.
* Redefined new powerful PANE that accepts easy-to-change multiple panes.
* Many new flags for each style to better determine the overall structure of a user interface. (Find the "Cancel" button with one line of code.)
* Style browser
* Basic state-aware skin system, storing state and appearance information in separate files
* Automatic event throttling to make sure the UI remains responsive, even with big and heavy layouts (thanks to Gabriele Santili for this work)
* Source Notes

All sources are now available only through GitHub.

[Main Page (Most Updated Version)](https://github.com/henrikmk/VID-Extension-Kit/)

* Source Download
  * [ZIP](https://github.com/henrikmk/VID-Extension-Kit/zipball/master)
  * [TAR](https://github.com/henrikmk/VID-Extension-Kit/tarball/master)

Documentation Notes
Documentation is being reorganized and split in smaller parts. The documentation for build 003 is no longer valid.

Documentation Update as of February 2018
The following documents can be considered current:

* Actors
* Lists

### Examples

PUT IMAGES HERE

### Example code

```
PUT SIMPLE EXAMPLE CODE HERE
```

Vid extension Kit documentation is split into the following sections:

* User Documentation
  * [Basic Documentation](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/User-Documentation)
  * [ALL Styles](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/ALL-Styles)
  * [USR Panels](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/USR---Panels)
  * [USR Lists](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/USR---List)
  * [USR Menu Face](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/USR---Menu-Face)
  * [Compound Styles](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/Compound-Styles)
  * [USR Actors](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/USR---Actors)
  * [USR Functions Reference](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/USR---Functions-References)
  * [USER Extra Functions](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/USR---Extra-Functions)
  * [USR Skin System](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/USR---Skin-System)
* Developer Documentation
  * [Dev Design of VEK](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/DEV---Design-of-Vid-Extension-Kit)
  * [DEV Internals](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/DEV---Internals-of-Vid-Extension-Kit)
  * [DEV Styles Documentation](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/DEV---Styles-documentation)
  * [DEV Actors](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/DEV---Actors)
* Source Insight
  * [DEV Source Structure](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/DEV-Structure)
  * [DEV Source Overview](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/DEV---Source-Overview)
  * [DEV Source Coding Style](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/VEK-Source-Coding-Style)

* Examples
  * [Baby Steps](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/Babysteps)
  * [Opening a Window](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/Opening-a-Window)
  * [ALL Examples](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/EXP-All-the-Examples)
  * [USR Dems](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/USR---Demos)
  * [List Examples](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/EXP-Lists)
* [Glossary](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/Glossary)
* [Links](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/Links)
* [BUGS](http://97.107.135.89/bugs/view-tickets.rsp)

* Personal Notes of Giuseppe Chillemi
  * [Personal Notebook](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/A-notebook-on-Vid-Extension-Kit-Wiki-and-Source)
  * [Code Notes](https://github.com/GiuseppeChillemi/VID-Extension-Kit/wiki/Code-Notes)

* News
  * [Commits in VEK Master Branch](https://github.com/henrikmk/VID-Extension-Kit/commits/master)
  * [Commits in the local Branch](https://github.com/GiuseppeChillemi/VID-Extension-Kit)

#### Licensing Notes

The license of this project is currently being negotiated with REBOL Technologies.