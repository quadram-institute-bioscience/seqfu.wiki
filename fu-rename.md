# fu-rename

⚠️ This program's APIs are not finalized

A program to rename FASTA / FASTQ sequences, compressed or not

```
	Usage:
	fu-rename [options] InputFile.fa [...]

	-p, --prefix STRING
		New sequence name (accept placehodlers),
		default is "{b}"

	-s, --separator STRING
		Separator between prefix and sequence
		number

	-r, --reset
		Reset counter at each file

	example:
	fu-rename -p '{b}' test.fa test2.fa > renamed.fa

	Placeholders:
	{b} = File basename without extensions
	{B} = File basename with extension
```