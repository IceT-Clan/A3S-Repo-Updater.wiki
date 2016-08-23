# A3S Repository Updater Documentation
## Configs
in XML Format:

1. workshop.mods
1. github.mods
1. pre-configured.mods
1. other.mods

## Format
1. basic idea of all configs:
 * isEnabled,DisplayName,Name,Source,how to download,how to install
2. workshop.mods
 * isEnabled,DisplayName,Name,id
3. github.mods
 * isEnabled,DisplayName,Name,Source,location of mod in dowload



## a3s.py
### BrainStorm
    choose mods to update when updating
    
### Arguments
    none -> manage
    -h, --help          show this helpscreen
    -v, --version       current (hardcoded) Version
    add                 add a mod
    change modname      change modname
    remove modname      remove modname
    list all            list all mods
    list active         list all active mods
    list inactive       list all inactive mods
    manage              list all mods; enable/disable mods; access to change, remove
    manage modname      enable/disable modname; access to change, remove
    
### Code

