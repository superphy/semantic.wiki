## Debian
- install `munge` and `libmunge2`
- install `slurm-wlm` and `slurm-wlm-basic-plugins` (the package `slurm` is not the workload manager)
- create a basic `slurm.conf` file by opening `/usr/share/doc/slurmctld/slurm-wlm-configurator.html` in a web-browser
- save the created file to `/etc/slurm-llnl/slurm.conf`
- create the user `slurm` on the system
- change ownership of `slurmctld` to `slurm`: `sudo chown slurm /var/lib/slurm-llnl/slurmctld`
- make sure the log-file location in the `slurm.conf` file are writable by user `slurm` (eg. `chown` the current locations, or change the location to `/home/slurm/whatever_the_file_name_is_not_this_literal_text` for the files)
- start `slurmctld` with `sudo /etc/init.d/slurmctld start`
- start `slurmd` with `sudo /etc/init.d/slurmd start`
- now `sinfo` should give you a non-error, and display the column headers for SLURM jobs


## CentOS
