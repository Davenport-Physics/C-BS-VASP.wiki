# Introduction

To use CBSVASP make sure that you have at **least** the EIGENVAL file within the same directory as the CBSVASP executable. You may also provide an OUTCAR file if you want CBSVASP to automatically extract and subtract the fermi energy from each band.

Be sure to checkout the [runtime arguments wiki](https://github.com/Davenport-Physics/C-BS-VASP/wiki/Runtime-arguments) for more information regarding runtime use.

Also checkout the [precompiled binaries wiki](https://github.com/Davenport-Physics/C-BS-VASP/wiki/Download-precompiled-binaries) for generically compiled binaries per platform. Currently only 64 bit Linux is supported, however a Windows binary will eventually be available for download.

## Assumptions made by the program

The program assumes the following information.

1. You want to generate both a Spin up and Spin down bandstructure
2. If you do not provide any filename, the code will generate two files called SpinUp and SpinDown
3. If you do provide a filename, the code will generate two files called "provided-filename"-Up and "provided-filename"-Down. Ex. **-f Generic** will cause the code to generate Generic-Up and Generic-Down.
4. It assumes that you want previous band-structure files to be deleted. Ex. Suppose SpinUp and SpinDown already exist and you rerun the code without providing a different filename, SpinUp and SpinDown will then be deleted and replaced by a new SpinUp and SpinDown file.

## Example Usage

./CBSVASP -all

./CBSVASP -o Generic-File-name -auto

./CBSVASP -debug -o Generic-File-name -fe 4.9281 -auto