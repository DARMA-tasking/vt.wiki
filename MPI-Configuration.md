This page is for listing configuration/version information for different MPI implementations on target platforms.

## Mutrino with Cray MPI

The man page for MPI configuration can be found by running: `man intro_mpi`

[[images/mutrino-mpi-config-parameters.png]]

## Vortex with IBM Spectrum MPI

The man page for MPI configuration can be found by running `man ompi_info` and `ompi_info`.

Here is a reference to the IBM Spectrum MPI manual that discusses how to tune the implementation: [IBM Spectrum MPI Guide](https://www.ibm.com/support/knowledgecenter/SSZTET_EOS/eos/guide_101.pdf).

You can use `ompi_info --param all all` to see the options.