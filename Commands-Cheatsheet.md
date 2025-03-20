# Commands-Cheatsheet
List of commands that I often use


## Scripting

## Docker Issues

### When I can't restart, stop, or kill a container

References:
- https://stackoverflow.com/questions/31365827/cannot-stop-or-restart-a-docker-container
- https://stackoverflow.com/questions/20389799/using-output-of-awk-to-run-command

This gets the user and pid of the process associated with the particular container and prints <<user>><<pid>>
```bash
ps aux | grep <<container id>> | awk '{print $1 $2}'
```

Then run:

```bash
kill -9 <<pid>>
```

Or run the following one liner
This allows me to kill processes in the same command instead of printing
```bash
ps aux | grep <<container id>> | awk '{ system("kill -9 " $2) }'
```

### Rename

```bash
rename 's|\s\(2022\).*\)||' Jujutsu\ Kaisen\ 19*
```

```bash
rename -n 's|(\[Wild Fang Project\])(.*)(.cbz)|$2 $1$3|' \[Wild\ Fang\ Project\]Grappler\ Baki\ vol\ *
```

### AWK

```bash
awk '/.*Invalid user.*/ {ip[$10] ++} END {for (i in ip) print i, ": ", ip[i]}' auth.log.1
```

```bash
# Loops through file for each {} I believe
awk <option> 'BEGIN {} {} END{}' <input_file>
```

```bash
iptables -L -n | awk '$1=="REJECT" && $4!="0.0.0.0/0"'
```

### Expect

Expect is a program/programming language that allows you to automate running a command and input things based on what the command outputs. It supports things like inputting passwords (usually not supported with piping and redirects), choosing what to input based on the given output (think different paths of the program tree), doing things based on exact output or regex, using environment variables: $env(<env_name>) etc.

Programming language: tickle?

Autoexpect is a command that allows you to automate creating an expect script based on the commands outputs and your inputs.

### Get Full Path of Script

```bash
path=$(dirname "$(readlink -f "$0")")
```

## Mounting Drives

### SMB Mount

```bash
sudo mount -t cifs -o username=swiftd.adm //<server name>/<dir> <path to dir to mount>
```
  
## Networking

### Networking with RHEL

```bash
nmcli con add con-name "static-ens32" ifname ens32 type ethernet ip4 xxx.xxx.120.44/24 gw4 xxx.xxx.120.1
nmcli con mod "static-ens32" ipv4.dns "xxx.xxx.120.1,8.8.8.8"
nmcli con up "static-ens32" iface ens32
nmcli con show
nmcli con del ens32
```

### IP Reset via DNS

```bash
if sudo grep -q /etc/dhcp/dhclient.conf -e 'interface "ens160" {\n\tsend host-name = gethostname();\n\tsend dhcp-requested-address 192.168.10.101;\n}';
then
  sudo dhclient -r -v && sudo dhclient -4 -d -v -cf /etc/dhcp/dhclient.conf ens16- && sudo reboot;
else
  sudo echo 'interface "ens160" {\n\tsend host-name = gethostname();\n\tsend dhcp-requested-address 192.168.10.101;\n}' >> /etc/dhcp/dhclient.conf;
  sudo dhclient -r -v && sudo dhclient -4 -d -v -cf /etc/dhcp/dhclient.conf ens16- && sudo reboot;
fi
``` 

or 

```bash
if ! sudo grep -q /etc/dhcp/dhclient.conf -e 'interface "ens160" {\n\tsend host-name = gethostname();\n\tsend dhcp-requested-address 192.168.10.101;\n}';
then
  sudo echo 'interface "ens160" {\n\tsend host-name = gethostname();\n\tsend dhcp-requested-address 192.168.10.101;\n}' >> /etc/dhcp/dhclient.conf;
fi

sudo dhclient -r -v && sudo dhclient -4 -d -v -cf /etc/dhcp/dhclient.conf ens16- && sudo reboot;
``` 

## Systemd Services

systemctl commands:

- **enable**: enables on boot
- **status**: gets status
- **restart**
- **start**
- **reload**

```bash
journalctl -u service-name.service
journalctl -u service-name.service -b
journalctl -u service-name
```

Just use the journalctl command, as in:

```bash
journalctl -u service-name.service
```

Or, to see only log messages for the current boot:

```bash
journalctl -u service-name.service -b
```

For things named <something>.service, you can actually just use <something>, as in:

```bash
journalctl -u service-name
```

```bash
journalctl -u swag -n 100 --no-pager
```

## Just CLI Stuffs  

Run a command in the background and disown
```bash
ctrl-z
bg
disown
```
  
```bash
grep -rnw <dir> -e 'pattern'
```
  
```bash
find [where to start searching from] [expression determines what to find] [-options] [what to find]
find <dir to search from> -name:option for file name 'pattern'
find ./ -name 'example.txt'
find . -type d/f -name <name> | xargs rm -r # type for dir/file, name for name, xargs calls rm for us since rm can't pipe, xargs doesn't do spaces well
find <search_dir> -depth -type d/f -name <name> -exec rm -rv '{}' \;
```

## ClamAV

Must use fdpass if file permission denied.

```bash
clamdscan -i --fdpass <directory>
```

## Change ownership of files

```bash
sudo chown -R user:group <dir>
```
-R - recursive

# Documentation

## Ansible

### Vars
- https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html
  
## OSCAP
  
### Link
- https://community.tenable.com/s/question/0D5f200006Ec9SGCAZ/disa-stig-against-centos

## Python

  ```python
  import re
  with open("U_CAN_Ubuntu_20-04_LTS_STIG_V1R1_Manual-xccdf.xml") as fin, open('output', 'w') as fout:
    for line in fin:
      matches = re.findall('idref=\"V-\d\d\d\d\d\d', line)
      fout.writelines(match + '\n' for match in matches)
  ```

## SSH
  
### Generate SSH key
  
  ```bash
  ssh-keygen -b 4096
  ```
  
### View SSH Key Size
  
  ```bash
  ssh-keygen -lf <path_to_public_key_file>
  ```
