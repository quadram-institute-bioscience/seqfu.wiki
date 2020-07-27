# Design guidelines

This tool suite started as a heterogeneous collection of scripts, hence it became needed to adopt a minimum set of guidelines.

## Splash screen

A script, when invoked without any parameter, should print on the standard error a message like:

```
    fqc - FASTA/FASTQ counter 0.70
    ---------------------------------------------------------------
    USAGE:
    fqc [options] FILE1 FILE2 ... FILEn

    fqc --help for full manual

```

If some important options are mandatory to have basic functionality, they should be mentioned also without invoking `--help`.

If the script accepts an *input stream*, it is recommended that it prints the splash screen if no other argument was supplied.

## Manual

When invoked with `--help` the program should display a *man style* manual, provided by `Pod::Usage`. The POD documentation should be converted to HTML and markdown and added to this repository documentation. If the documentation is short, a simple list of parameters can be used.

## Input files and standard input

When a single input file is requested (or a set of independently processed input files), the recommended styles are (the last example is for scripts reading from the standard input):
```
program_name [options] FILE
program_name [options] FILE1 [FILE2 ... FILEn]
program_name [options] [FILE1 ... FILEn]
```
If the '-' character is supplied among the (or as the sole) filenames, it will be interpreted as _read from STDIN_.