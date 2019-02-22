## Interface auto-connection request for the gallery-dl snap

Dear @reviewers, I would like to request the following interface auto-connection for <https://snapcraft.io/gallery-dl> according to the [process for aliases, auto-connections and tracks](https://forum.snapcraft.io/t/process-for-aliases-auto-connections-and-tracks/455).

| Interface Name | Reasoning |
| :-: | :-: |
| `personal-files`<br>For accessing `$HOME/.config/gallery-dl` directory and `$HOME/.gallery-dl.conf` file | This is the user configuration directory and file of gallery-dl ([source](https://github.com/mikf/gallery-dl#configuration)) |
| `system-files`<br>For accessing `/etc/gallery-dl.conf` directory | This is the system-wide configuration file of gallery-dl ([source](https://github.com/mikf/gallery-dl#configuration)) |
