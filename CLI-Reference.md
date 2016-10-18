The `procfile` command line tool is your primary way of interacting with Procodile. It handles starting, stopping, restarting as well as providing information about the status of your application. This page outlines each of the commands that are available along with the additional options that they support.

## `start`

The `start `command will start all your application's processes. If the Procodile supervisor process is not running, it will first start that for you. The supervisor process is designed to remaining running at all times so you shouldn't need to worry about this.

* `-p` or `--processes` - by default all process types will be started, if you'd prefer to only start  certain processes you can pass a list here. For example `web,worker,cron`.
* `-t` or `--tag` - the tag to assign to any new processes started by this action. See the [[process tagging|Process-Tagging]] page for more information about this.

The following options are only available if the supervisor is not already running. If it is running, you'll need to stop it and then restart it with the options you need from below.

* `-f` or `--foreground` - this will keep the Procodile application in the foreground rather than running it in the background. If you CTRL+C while running in the foreground, all processes will be stopped.
* `--clean` - this will remove the contents of your `pids` directory before starting. This avoids the supervisor picking up any old processes and managing them when it shouldn't.
* `--no-respawn` - this will disable all respawning of processes managed by Procodile. If a process stops working, it will stay like that until started again.
* `--stop-when-none` - when enabled, the supervisor process will be stopped when there are no processes monitored.
* `-d` or `--dev` - this is the same as specifying `--foreground`, `--brittle` and `--stop-when-none`. It's ideal when you want to run your application in the foreground when developing it because processes with issues won't just be started blindly.

## `stop`

This will stop your application's processes. By default, the Procodile supervisor process will continue to run in the background and will await your instructions.

* `-p` or `--processes` - by default all process types will be stopped, if you'd prefer to only stop certain processes you can pass a list here. You can stop individual types or instances. For example `web.2,worker` to stop the web.2 process and all worker processes.
* `-s` or `--stop-supervisor` - when stopping, the supervisor will remain running but if you'd like to stop it when all processes are stopped you can pass this option.

## `restart`

This will restart your application's processes. This is usually run the most frequently and will likely be used each time you deploy code or make changes to your application code.

* `-p` or `--processes` - by default all process types will be restarted, if you'd prefer to only restart certain processes you can pass a list here. You can restart individual types or instances. For example `web.2,worker` to restart the web.2 process and all worker processes.
* `-t` or `--tag` - the tag to assign to any new processes started by this action. See the [[process tagging|Process-Tagging]] page for more information about this.
