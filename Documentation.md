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



## Code
### installer.py
--Code should never change--
#### Arguments:
    -h, --help      print help
    none -> update
    remove          delete all files (conf optional)
    update          get latest from github
    
#### Functions
    if args = none or args = update
        goto update
    if args = remove
        goto remove
    
##### update()

current_version is hardcoded to a3s-repo-updater.py -v or --version

    if newest_version from github is newer then current_version
        get latest build from github
        replace old files with new ones except installer.py
    quit

##### remove()
    ask user if he really wants to remove
    if answer is yes
        ask if user wants to keep configs
        if answer is yes
            remove all
        else
            remove all except configs
    quit

## a3s-repo-updater.py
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

