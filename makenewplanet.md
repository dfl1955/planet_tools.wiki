makenewplanet creates a directory, and a log control file. It is /bin/sh, and calls makelogctrzero. It can use a current directory as a model and therefore copy the template and configuration files. It will delete the directory and log control file. It doesn’t create an output directory. It has a help and version flag.

./makenewplanet [-h|-?|-help|--help]|[-v|-ver|--version]|[-d|-destroy]|[-m|-model modelname ] name

The modelname does not work and is designed to allow template, config and image files to populate the new folder. It should be possible to name one of the theme folders as the model source. The theme folders may be missing a config file. 


