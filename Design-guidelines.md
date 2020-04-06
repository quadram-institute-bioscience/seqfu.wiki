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

If some important options are mandatory to have a basic functionality, they should be metioned also without invoking `--help`.

If the script accepts an *input stream*, it is recommended that it prints the splash screen if no other argument was supplied.