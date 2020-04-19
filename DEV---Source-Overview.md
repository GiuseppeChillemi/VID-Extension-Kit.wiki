VID Extension Kit - Developers Reference

	Author: Henrik Mikael Kristensen

===Introduction

This document is for those who wish to develop new styles for the VID Extension Kit and also help fixing issues in the source code for the VID Extension Kit

===Building

The VID Extension Kit consists of multiple source files that can be combined into one uncompressed file, using the <tt>build.r</tt> file:

	>> do %build.r
	Script: "VID Build" (5-Apr-2009)
	Building VID Extension Kit
	Wrote 157821 bytes. Done.
	>> _

The output file, vid-ext-kit.r is put in the same directory as the source files.

TBD:
...
Building and including works..
...
### Building process

Building script [build.r](https://github.com/GiuseppeChillemi/VID-Extension-Kit/blob/master/build/build.r) appends all the interest files in a block defined as (guess!) `code` [here](https://github.com/GiuseppeChillemi/VID-Extension-Kit/blob/0d0dfecf94215aa331c36043a1838f97d5d53873/build/build.r#L30). The functions [add-file](https://github.com/GiuseppeChillemi/VID-Extension-Kit/blob/0d0dfecf94215aa331c36043a1838f97d5d53873/build/build.r#L32) and [add-binary](https://github.com/GiuseppeChillemi/VID-Extension-Kit/blob/0d0dfecf94215aa331c36043a1838f97d5d53873/build/build.r#L42) are used to append scripts and binary file 64 bit encoded to the `code` block.

The very first piece of code which is appended to the block is the line which defines "do nothing but comment" function: `---: func [s][]` with code [`append code [---: func [s][]]`](https://github.com/GiuseppeChillemi/VID-Extension-Kit/blob/0d0dfecf94215aa331c36043a1838f97d5d53873/build/build.r#L48). `add-file` uses `load/header` in `data: load/header` to load the header as object, so each its words can be referenced. `add-file` then appends to `code` the function `---` and the name of the script in`header/tittle` as argument (a string). The second `append` adds the script we are going to include to `code` block without the header (which has previosly been [removed](https://github.com/GiuseppeChillemi/VID-Extension-Kit/blob/0d0dfecf94215aa331c36043a1838f97d5d53873/build/build.r#L35)) 

This is the final aspect of an included part:

set 'arrow-left.png load 64#{

===Including

If you simply want to include the sources as-is in the current work project, use <tt>include.r</tt>:

	>> do %include.r
	>> _

===Source Overview

Here is a descriptive and auto-generated list of each source file:

To Be Written
