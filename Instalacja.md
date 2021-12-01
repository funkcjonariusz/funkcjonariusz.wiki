### First stage - installing Kali Linux

1. Download Kali Linux Live from [here](https://www.kali.org/downloads/). You can choose:

- 32-bit version - this version can be run on both 32-bit, and most 64-bit computers, so it is more universal (however since 2020, with each month there are more and more new UEFI-based computers and servers, that can't boot 32-bit images - eg. Dell PowerEdge T-series models made at least since 2020)
- 64-bit version - this version will run on any 64-bit computer or server, including the newest ones, but won't run on 32-bit hardware at all

2. Write the downloaded image to your chosen USB device (at least 8GB required just for testing, but 240GB-2TB [recommended](Recommended-hardware) for "production" usage):

`dd if=kali-linux-2021.1-live-amd64.iso of=/dev/sdb status=progress`

3. Create the third partition on that USB device (preferably [LUKS-encrypted](LUKS-performance)):

- if you use Windows, boot into Kali Linux
- if you use Linux, you can do it straight from your computer

The exact instructions can be found [here](https://www.kali.org/docs/usb/usb-persistence/) - however we suggest to setup stronger encryption parameters, to avoid brute forcing your chosen password:

`cryptsetup --cipher aes-xts-plain64 --key-size 512 --hash sha512 --iter-time 5000 --debug --verify-passphrase luksFormat /dev/sdb3`

### Second stage - installing and configuring Drive Badger

1. Boot into your new Kali Linux (in persistent mode), make sure that you have working Internet connection, open the terminal, execute `sudo su -` to become root, and execute:

```
apt update
apt install git
git clone https://github.com/drivebadger/drivebadger /opt/drivebadger
git clone https://github.com/drivebadger/compat /opt/drivebadger/external/compat
```

2. Now you need to clone all chosen [configuration repositories](Configuration-repositories) and [hook repositories](Hook-repositories) into respectively `/opt/drivebadger/config` and `/opt/drivebadger/hooks` directories:

- this includes also your own (or 3rd party) repositories outside [github.com/drivebadger namespace](https://github.com/drivebadger)
- for Github private repositories, see scripts inside `/opt/drivebadger/internal/git` directory - you can use them to setup deployment keys, to update everything using `/opt/drivebadger/update.sh` script next time
- you can also use SVN repositories
- you can also manually create subdirectories there

3. Make sure that you cloned everything that you want to use (see our [reference install script](Install-script) as checklist). So far, you can safely reboot Kali Linux, how many times you need.

4. Open the terminal, execute `sudo su -` to become root, and execute:

`cd /opt/drivebadger/setup/2020.3 && ./install.sh`

This will:

- "arm" your USB device by setting `/etc/rc.drivebadger` script to be run on each boot (even on your own computer, so don't execute this prematurely)
- enable ssh server to also run automatically after each boot (default password is `kali`)
- disable graphical mode (operator still can start it manually by running `startx` after boot)

If you don't want to disable graphical mode, execute in the same terminal:

`systemctl set-default graphical.target`


# Skrypt

Below, it's the full installation script, that you should run on your Kali Linux terminal:

```
sudo su -

# now you should become root

apt update
apt install git

git clone https://github.com/drivebadger/drivebadger /opt/drivebadger
git clone https://github.com/drivebadger/hook-wcxftp /opt/drivebadger/hooks/hook-wcxftp
git clone https://github.com/drivebadger/hook-fstab /opt/drivebadger/hooks/hook-fstab
git clone https://github.com/drivebadger/exclude-windows /opt/drivebadger/config/exclude-windows
git clone https://github.com/drivebadger/exclude-macos /opt/drivebadger/config/exclude-macos
git clone https://github.com/drivebadger/exclude-linux /opt/drivebadger/config/exclude-linux
git clone https://github.com/drivebadger/exclude-antivirus /opt/drivebadger/config/exclude-antivirus
git clone https://github.com/drivebadger/exclude-software /opt/drivebadger/config/exclude-software
git clone https://github.com/drivebadger/exclude-devel /opt/drivebadger/config/exclude-devel
git clone https://github.com/drivebadger/exclude-user /opt/drivebadger/config/exclude-user
git clone https://github.com/drivebadger/exclude-erp /opt/drivebadger/config/exclude-erp
git clone https://github.com/drivebadger/compat /opt/drivebadger/external/compat
git clone https://github.com/drivebadger/ext-veracrypt /opt/drivebadger/external/ext-veracrypt

# make sure that these are all repositories you need, and then continue...

cd /opt/drivebadger/setup/2020.3 && ./install.sh
```
