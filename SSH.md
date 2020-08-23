##### install ssh:

```console
$ sudo apt update
  sudo apt install openssh-server
```
##### check ssh:

```console
$ sudo systemctl status ssh  // or //  sudo service ssh status
```
##### allow others to connect to you:

```console
$ sudo ufw allow ssh:
```
##### connect to remote host

```console
$ ssh username@ip_address
```
##### If you want to copy a directory from machine a to b while logged into a:

```console
$ scp -r /path/to/directory user@ipaddress:/path/to/destination
```
##### If you want to copy a directory from machine a to b while logged into b:

```console
$ scp -r user@ipaddress:/path/to/directory /path/to/destination
```