## TODO: translat`

Każda partycja źródłowa, rozpoznana przez Funkcjonariusza w trakcie ataku, pomiędzy jej zamontowaniem (`mount`), a rozpoczęciem właściwej operacji eksfiltracji danych (`rsync`), 



Each partition recognized by Drive Badger during attack, between `mount` and `rsync`, is passed through series of hooks. Hooks are functional plugins, cloned into `/opt/drivebadger/hooks` directory, processing given filesystem in some more intelligent way, than just copying all data.

### Available hooks

- [`hook-fstab`](https://github.com/drivebadger/hook-fstab) - look for `/etc/fstab` files, extract all statically defined `smbfs`/`cifs` and `nfs` shares and exfiltrate them
- [`hook-wcxftp`](https://github.com/drivebadger/hook-wcxftp) - look for Total Commander's `wcx_ftp.ini` files with saved FTP passwords, extract and decode passwords, and exfiltrate FTP accounts

### Writing new hooks

You can implement your own hooks. Each hook repository must contain `hook.sh` script, accepting 2 arguments:

- source path (where the partition is mounted)
- target root directory (where the exfiltrated data should be written)
