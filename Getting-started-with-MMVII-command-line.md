## Introduction

**MMVII** is mainly used as a command line tool. It is the easiest way to do exactly what you want and be able to automatize pipelines.

It is recommended to use a Bash-compatible command line, as Linux users do.

For Windows users, Bash is also recommended, as its syntax is compatible with all examples and command line completion is possible.
To get Bash, install **Git for windows** as described here:
[https://git-scm.com/install/windows](https://git-scm.com/install/windows)

It will install **git bash** that is recommended for MMVII.


## Enable Command Line Completion
Enabling command line completion is *VERY* useful for MMVII. You can learn how to do it for your system here:
[https://github.com/micmac-V2/MMVII#mmvii-command-completion](https://github.com/micmac-V2/MMVII#mmvii-command-completion)


## Basic command line usage

All the commands start with the **MMVII** executable name. It has to be in your system PATH, as described in:
[https://github.com/micmac-V2/MMVII#micmac-v2-mmvii](https://github.com/micmac-V2/MMVII#micmac-v2-mmvii)

To see all the possible commands in MMVII, just call it without any argument:
```
MMVII
```
You will see all the possible commands, with a short description. With Bash you also have colors in the output!
<img src="https://github.com/user-attachments/assets/88aa773f-a14f-426f-9f0b-2eb00c8ea882" />

To search for all the commands corresponding to a keyword, just use: `MMVII keyword`. For example:

```
MMVII GCP
```
As there is no command named `GCP`, MMVII will show you the commands corresponding to this keyword:
<img src="https://github.com/user-attachments/assets/a26eb969-0160-4b46-ad76-b561d1b03d25" />

The command syntax is: `MMVII Command Arguments...`

We will illustrate it with the `TestProj` command, used to test the libproj installation and test points convertion between different CRS (Coordinate Reference Systems).
To get the command help:

```
MMVII TestProj
```
<img src="https://github.com/user-attachments/assets/d924b434-4a41-45a2-8688-c3064395dae6" />


We get a (very short) description of the command, as well as the list of its mandatory and optional arguments.

The arguments are to be used this way:

`MMVII Command MandatoryArgument1 MandatoryArgument2 ... OptionalArgumentName=Value  OptionalArgumentName=Value...`

The mandatory arguments values have to be given to the command, in the order of the command help.
The optional arguments can be given if needed, in any order (after all the mandatory arguments), and with the syntax `name=value`.

Lets test the conversion from WGS84 (EPSG:4326) to Lambert 93 (EPSG:2154).
We will give  `'EPSG:4326'` for the value of the first mandatory argument `Input SysCo definition` and `'EPSG:2154'` for the value of the second mandatory argument `Output SysCo definition`:
```
MMVII TestProj 'EPSG:4326' 'EPSG:2154'
```
Here the command will display the libproj steps to convert from the input CRS to the output CRS.

You can get the command help at anytime with the `-help` argument:
```
MMVII TestProj 'EPSG:4326' 'EPSG:2154' -help
```

The command line completion helps to write commands. It can be used for command names and arguments.
To get completion, just use the `<tab>` key during command line writing. It may complete names or show documentation and possible values.

Some examples:

 * `MMV<tab>` => `MMVII`
 * `MMVII <tab>` => shows all possible commands
 * `MMVII Test<tab>` => hows all commands starting with `Test`
 * `MMVII TestP<tab>` => `MMVII TestProj`, as there is only one command starting with `TestP`
 * `MMVII TestProj <tab>` => shows the documentation for first mandatory argument: `>Expect <string>: Input SysCo definition`
 * `MMVII TestProj 'EPSG:4326' <tab>` => shows the documentation for second mandatory argument: `>Expect <string>: Output SysCo definition`
 * `MMVII TestProj 'EPSG:4326' 'EPSG:2154' <tab>` => shows all the possible optional arguments names
 * `MMVII TestProj 'EPSG:4326' 'EPSG:2154' TestP<tab>` => fills the optional argument name `MMVII TestProj 'EPSG:4326' 'EPSG:2154' TestPoint=`

We can then easily add optional arguments to our command. The only optional argument specific for this command is `TestPoint`, to give a 3D points coordinates to test the conversions between input and output CRS.

```
MMVII TestProj 'EPSG:4326' 'EPSG:2154' TestPoint=[2.424341,48.844670]
```




