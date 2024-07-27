
OpenDroneMap

some info taken from https://docs.opendronemap.org/installation/

Installation: 

It is recommended to use docker for running ODM, whether you are on Windows, macOS or Linux.
```
ssh osboxes@192.168.1.xx/
/mnt/share/100MEDIA/100MEDIA
```
Try purging before install:

```
apt install virtualbox-guest-utils virtualbox-guest-x11
```

To enable HTTP on Ubuntu 22.04, you can install and configure the Apache web server:

Update the package indexes:
 
`sudo apt update`

Install Apache:
 
`sudo apt install apache2`

Restart the system

Start the Apache service:

 `sudo systemctl start apache2`

Set Apache to start at boot: 

`sudo systemctl enable apache2`

Check the status of the Apache service:

 `service apache2 status`

Create a non-root user with sudo privileges. This is safer than logging in as root, which is potentially dangerous.
create a new user:

`adduser jdoe`

Answer the following questions and set a new password.
 
Hit ENTER key to bypass un-needed values:

	• New Password – [newpassword]
	• Confirm Password – [newpassword]
	• Full Name
	• Room Number
	• Work Phone
	• Home Phone
	• Other
	• Is the information correct? – Y

The new user needs sudo privileges to run root commands:

`usermod -aG sudo jdoe`

Run root commands as your user prefaced by sudo,  local account PW is required.

``sudo systemctl start apache2``
``sudo systemctl enable apache2``
``service apache2 status``

```
ifconfig
ip addr
adduser jdoe
usermod -aG sudo jdoe
ufw app list
ufw allow OpenSSH
ufw enable
ufw status
exit
```

**Install on Ubuntu / Debian**

Commands to type:
#+BEGIN_QUOTE
$ sudo apt update

#+END_QUOTE
#+BEGIN_QUOTE
$ curl -fsSL https://get.docker.com -o get-docker.sh

#+END_QUOTE
#+BEGIN_QUOTE
$ sh get-docker.sh

#+END_QUOTE
#+BEGIN_QUOTE
$ sudo apt install -y git python python-pip
#+END_QUOTE


Install on CentOS / RHEL
Commands to type:
#+BEGIN_QUOTE
$ curl -fsSL https://get.docker.com -o get-docker.sh

#+END_QUOTE
#+BEGIN_QUOTE
$ sh get-docker.sh

#+END_QUOTE
#+BEGIN_QUOTE
$ sudo yum -y install git python python-pip
#+END_QUOTE

Install on Fedora
Commands to type:
#+BEGIN_QUOTE
$ curl -fsSL https://get.docker.com -o get-docker.sh

#+END_QUOTE
#+BEGIN_QUOTE
$ sh get-docker.sh

#+END_QUOTE
#+BEGIN_QUOTE
$ sudo dnf install git python python-pip
#+END_QUOTE



Then open a web browser to http://localhost:8000.

http://192.168.1.xx:8000

From <https://docs.opendronemap.org/installation/> 


