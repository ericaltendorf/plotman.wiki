The default configuration file used as a starting point is located [here](https://github.com/ericaltendorf/plotman/blob/main/src/plotman/resources/plotman.yaml).

Follow this guide to set up archiving: [Archiving](https://github.com/ericaltendorf/plotman/wiki/Archiving).

## Versions

Starting with v0.4, plotman will check for configuration file versions.  This will allow errors on upgrades and in the future perhaps automated assistance with migrating to new versions.  The version is stored in the configuration as a top level key named `version` with a list of integers as the value.  For example, the first version could be written explicitly as follows.

`version: [0]`

### `0` (< v0.4, implicit)

This is the 'original' version used by plotman.  Versioning was not actually implemented and therefor this version is implicitly defined and not actually present in the configuration file.  When migrating from the original configuration file to v1 you may prefer to backup your existing configuration, generate a new default configuration using `plotman config generate`, and then migrate your settings manually.

### `1` (v0.4)

This version is only applicable to https://github.com/ericaltendorf/plotman/tree/development for now.

#### `directories:`

The `log:` and `archive:` keys have been moved.  See below for their new locations and forms.

#### `archiving:`

The configuration of the archiving mode has changed significantly and existing configurations will not work.  While helpful for some, the use of rsync and rsyncd is certainly not applicable to all scenarios, especially local archival.  The new mechanism provides some builtin preset archival target definitions but also allows definition of arbitrary scripts for both the identification of the available directories and their free space as well as the actual transfer command.  

Presets are provided for both local rsync and remote rsyncd setups.  Note that the archival configuration section has moved to the top level and has been renamed for consistency.

```yaml
archiving:
  target: rsyncd
  index: 1
  env:
    site_root: /farm/sites
    user: altendky
    host: server
    rsync_port: 12000
    site: sites
```

```yaml
archiving:
  target: local_rsync
  index: 0
  env:
    site_root: /farm/sites
```

A complete list of the overrideable environment variables can be found in the [target definitions YAML file](https://github.com/altendky/plotman/blob/22ce23f7a97eb18cc67e7753063f022dad1c4c29/src/plotman/resources/target_definitions.yaml).  Variables with `null` values are required to be specified when using that target definition.  You should also refer to this file if you want to write your own target definitions by using the presets as examples. You can add your targets in your configuration file under `archiving:` `target_definitions:`.

#### `logging:`

The `directories:` `log:` parameter has been moved into a new top level `logging:` configuration group.  This new group and each of its present children have defaults and therefore are not required to be specified.

```yaml
logging:
        plots: /farm/logs/plots
        transfers: /farm/logs/transfers
        application: /farm/logs/plotman.log
```
