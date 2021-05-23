The default configuration file used as a starting point is located [here](https://github.com/ericaltendorf/plotman/blob/main/src/plotman/resources/plotman.yaml).

Follow this guide to set up archiving: [Archiving](https://github.com/ericaltendorf/plotman/wiki/Archiving).

## Versions

Starting with v0.4, plotman will check for configuration file versions.  This will allow errors on upgrades and in the future perhaps automated assistance with migrating to new versions.  The version is stored in the configuration as a top level key named `version` with a list of integers as the value.  For example, the first version could be written explicitly as follows.

`version: [0]`

### `0` (< v0.4, implicit)

This is the 'original' version used by .  Versioning was not actually implemented and therefor this version is implicitly defined and not actually present in the configuration file.

### `1` (v0.4)

This version is only applicable to https://github.com/ericaltendorf/plotman/pull/627.

The configuration of the archiving mode has changed significantly and existing configurations will not work.  While helpful for some, the use of rsync and rsyncd is certainly not applicable to all scenarios, especially local archival.  The new mechanism allows configuration of arbitrary scripts for both the identification of the available directories and their free space as well as the actual transfer command.  Configuration recipes for different use cases can be shared in the archival section of the wiki.  The following are two examples that will cover common cases.

#### Remote rsyncd

```yaml
        archive:
                 env:
                         command: rsync
                         site_root: /farm/sites
                 disk_space_script: |
                         #!/bin/bash
                         df -BK | grep " ${site_root}/" | awk '{ gsub(/K$/,"",$4); print $6 ":" $4*1024 }'
                 transfer_script: |
                         #!/bin/bash
                         "${command}" --skip-compress plot --remove-source-files --inplace "${source}" "${destination}"
                 transfer_process_name: "{command}"
                 transfer_process_argument_prefix: "{site_root}"
```

#### Local rsync

```yaml
        archive:
                 env:
                         command: rsync
                         site_root: /farm/sites
                         url_root: rsync://altendky@server:12000/sites
                 disk_space_script: |
                         #!/bin/bash
                         ssh altendky@server "df -BK | grep \" ${site_root}/\" | awk '{ gsub(/K\$/,\"\",\$4); print \$6 \":\" \$4*1024 }'"
                 transfer_script: |
                         #!/bin/bash
                         relative_path=$(realpath --relative-to="${site_root}" "${destination}")
                         "${command}" --bwlimit=80000 --skip-compress plot --remove-source-files --inplace "${source}" "${url_root}/${relative_path}"
                 transfer_process_name: "{command}"
                 transfer_process_argument_prefix: "{url_root}"
```