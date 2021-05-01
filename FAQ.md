## I've changed something in the config.yml but plotman isn't honoring my changes

The configuration is only parsed as a plotman command is launched. So if you are running `plotman interactive` when you change the config file, you'll have to `q` to quit and re-run `plotman interactive` to reflect any changes

## Can I pause plot creation when running `plotman interactive`?

Yes, press `p` to toggle active plot launching.  Other key commands are `a` to toggle archiving actions (if configured) and `q` to quit.

## What happens to my running plotting jobs if I quit `plotman interactive` or  `plotman plot` ?

Nothing, the existing plotting processes will continue.  Plotman is NOT plotting itself, it is simply triggering background `chia plots create` processes and monitoring them via the log files.  If you quit plotman, no new jobs will be triggered but running ones will continue. Plotman is stateless, i.e., if you restart it it will detect running jobs and continue following the settings in `plotman.yaml`.