You should already be familiar with the `Procfile` by this point. This file just contains the names of processes and the commands to run but there are lots of other configuration options which are available to you.

## Procfile.options

In order to add configuration for Procodile, you'll need to create a `Procfile.options` file in the root of your application. This works alongside your `Procfile` so you need to keep that too. It is recommended that you check your `Procfile.options` file into your repository.

Every option in this file is optional. If you don't configure something, the default will be used. Below is a full example `Procfile.options` file with examples and the current defaults.

```yaml
# The name of the application as shown on the console (default is 'Procodile')
app_name: Llama Kit
# The directory that all PIDs will be stored in (default is 'pids')
pid_root: tmp/procodile-pids
# The directory that the procodile log file will be stored (default
# is 'procodile.log')
log_path: log/procodile.log

# You can add environment variables which should be provided to any
# spawned processes
env:
  RAILS_ENV: production
  SECRET_KEY_BASE: XXX

# Per-process configuration options
processes:
  web:
    # The number of this type of process that should be started (default is 1)
    quantity: 2
    # The path to store STDOUT/STDERR output for this process (default is to store
    # in the procodile log)
    log_path: log/processs/web.log
    # The mode that should be used when restart this process (default
    # is term-start)
    restart_mode: usr2
    # The maximum number of respawns that are permitted in the re-spawn
    # window (default is 5)
    max_repawns: 10
    # The size of the respawn window (in seconds) (default is 3600)
    respawn_window: 300
    # The signal to send to terminate this process (default is TERM)
    term_signal: INT
    # Set the port (and address) that Procodile should listen on to proxy
    # TCP traffic to your instances when proxy mode is enabled (there is 
    # no default port and the default address is 127.0.0.1)
    proxy_port: 5050
    proxy_address: 0.0.0.0
    # Environment variables that will be given to all instances of this
    # process when they start
    env: 
      PORT: 5500
```

## Procfile.local

In addition to the options file, Procodile will also look in a `Procfile.local` file. It is recommended that this file is not checked into your repository and it used to override configuration on a per deployment/installation basis. For example, you may wish to increase/decrease the quantity of processes in certain situations.

As above, you don't need to add every option, just ones you wish to override.

```yaml
processes:
  worker:
    quantity: 4
```