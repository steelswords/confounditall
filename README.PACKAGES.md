# Package Installation

## Goals
The goals here are to make things as simple and clean as possible.

To that end, system packages are preferred **whenever possible**. Distros do a
reasonably good job of maintaining packages and keeping them working with the rest
of the system *most of the time*.

## Motivation
However, what I find the most frustrating is packages often break the longer you
depend on them. In rolling-release distros, this is usually because a package
updates its API in some breaking way and suddenly your configs don't work, or
some other program's integration doesn't work.
In fixed release distros, the problem is often the opposite: There isn't a new
enough version of package xyz for what you need, and you're stuck several versions
behind.

The end result is the same, though. You're left with a broken package, and the
only thing to do is upgrade your distro (difficult and fraught), pin the too-new
version (fraught), or build it from source (fraught mostly from an automation
perspective, and less so than the alternatives).

### Why not just use a rolling-release distro?
This is a fair point. Rolling-release distros at least offer relief in the way
they promise to eventually fix the *current* problems. (The subtext of course
being that new problems will also arise.)

But saying everyone should "just use Arch (btw)" is just as short-sighted as
saying, "If you want a working DE, you shouldn't have chosen an Nvidia GPU." The
fact of the matter is many Linux users **don't have the power of choice** over
their distros and hardware. If you are one of the lucky few I have to explain
this too, those who have never had to grapple with seeming arbitrary and
pointless restrictions set by corporate IT over the management of your issued
work computer, may you never have to! Take my word for it, though: The bigger the
company, the harder it is to have these freedoms of choice.

And that's the great thing about Linux! While we press forward with a utopian
demand for GPL, copylefted, "free as in speech" software for everyone, we also
have to make pragmatic allowances for interfacing with the real world. Just like
the kernel exports certain symbols with a GPL exemption, sometimes we have to
work with what we're given.

# Design

## User API: Installing a package
To install a package from a confounditall script or directory of scripts, one
simply has to call the function `confound_package_install`. This function takes
as its arguments the Confound Package Name and, as an optional second argument,
a minimum version (TODO: Also support maximum versions)

## Confound Package Names

**NOTE**: this section is under heavy development and active revision. Things
may change quickly and break things.

Because the goal of a confounditall script is to provide distro-agnostic setup
instructions, `confound_package_install` takes as its first argument a package
name. This name is the same across all supported platforms and distros. It is 
called the `Confound Package Name`. It is defined in several layers, discussed
below.

A list of `Confound Package Name`s is found in `distros/confound-packages`


### Layer One: Name Mapping
Layer two happens when there is a native package that corresponds to the
Confound Package Name, but they are different strings. For example, the Confound
Package Name `go` installs the binaries for compiling and installing programs
written in Go, but on Debian-based systems it maps to the `golang-go` package.

This is done in the `distros/{distroname}/package-name-map` file for your distro.

### Layer Two: Custom Installation Script
In this case, installation of a Confound Package Name is handled by a custom
script. For instance, the Arch version of Neovim is quite up to date, but the
Debian-based package (depending on the distro), can range from quite out of date
to hopelessly old. (Looking at you, Ubuntu 22.04 LTS, which still used Neovim
0.6 as of April 2026.)

Custom installation scripts are named after the package they install, and are
found in `distros/{distroname}/custom`


### Layer Three: Direct Mapping
Often, a package's `Confound Package Name` will be identical to the name used to
install it via a distro's native package. In this case, no additional
definitions are needed. Once Confounditall checks layers one and two
(described above), it tries passing the package name directly to the distro's
package manager for installation/upgrading.

In fact, it is partially for this reason that Confoundit exists at all. I want a
way to keep and maintain working configs for all my machines, and sometimes that
means building a recent version from scratch.


### The Default Fallthrough
So what if there is direct mapping, no name mapping, and no custom setup
instructions for a Confound Package? Welp, then I guess someone (maybe you,
perhaps?) has to add support for that package to your distro.

There will likely be a variable that can toggle if you want a "strict" behavior
here, which will kill your setup dead in the event of an unsupported
Confounditall Package Name; or a "permissive" behavior, which will flag it with
a warning, but let you proceed with as much of the other steps as possible.



# Using The Package Manager

The provided function `confound_package_install` installs the Confound Package
Name passed into it as an argument.


# Deprecated:

`counfound_package_install` first looks in the `distro_packages` associative
array supplied by the `distros/<distroname>/packages.sh` file. If the Confound
Package Name has an entry, and that entry is not prefixed by `$CONFOUND_CUSTOM_PACKAGE_PREFIX` (by default `_confound_custom_`), it is installed by passing it to the distro's
package manager.

Most of the code for this is found in `resources.d/03-package-manager.sh`

If, however, the Confound Package Name does map to `$CONFOUND_CUSTOM_PACKAGE_PREFIX`
