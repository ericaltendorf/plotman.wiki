When running `plotman status` or `plotman interactive` a short three-character string is used to define the status of the process. This state is pulled directly from `psutil` on the pid of the running plot.

## RUN
The process is currently running, meaning that it is reading and/or writing data to the disk.

## SLP
The process itself is asleep, but may still be reading and/or writing data to the disk. Chia in general will call several other processes when making a plot. It is not uncommon for a few processes to be in a standby mode, especially the chia plot process, of which the status we see in Plotman. Status `SLP` does not mean that your plotting has stopped.

## DSK
The disk itself is asleep and not running. Many disks will power themselves down by default when not in use and if not pre-configured to stay active or spin back up on access. This can be rectified for normal disks by making edits to disk power options via [hdparm -S <value>](https://man7.org/linux/man-pages/man8/hdparm.8.html). Unlike the `SLP`, this typically means that you are not actively plotting.

## STP
The process is stopped. You are not plotting at all and most likely need to run `plotman resume <id>` to resume operation.