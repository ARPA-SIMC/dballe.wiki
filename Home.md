Welcome to the dballe wiki!

The simplest way to use the dballe/wreport/bufr2netcdf software suite is by means of a
[singularity](https://sylabs.io/singularity/) or
[apptainer](https://apptainer.org/) container, distributed in
binary form on public Sylabs repository.

1. As a system administrator, install the `singularity` or the `apptainer` software package.

2. As a regular user download the `simc_tools_r8` container at the [specific
address](https://cloud.sylabs.io/library/dcesari/default/simctools) either interactively or
using the `singularity` tool directly:

```
singularity pull library://dcesari/default/simctools:simc_tools_r8
```

3. Run the software tools through the `singularity exec` command:

```
singularity exec ./simc_tools_r8.sif bufr2netcdf -h
```

A frequently needed singularity argument is the `-B <directory>`
(possibly repeated multiple times) which allows to "see" in the
container a mount point other than the one containing the user's home
directory.

You can also open a shell in the container and explore it
interactively with the command:

```
singularity shell ./simc_tools_r8.sif
```

For a more complete documentation, including the recipes for building the containers and a more detailed description of the individual containers available, see [this page in the nwprun package](https://github.com/ARPA-SIMC/nwprun/blob/master/README_container.md).



