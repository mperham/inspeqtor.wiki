Follow the directions below for your platform to install Inspeqtor Pro.  

**Please note:**

* Inspeqtor and Inspeqtor Pro only support 64-bit servers.
* Inspeqtor Pro will not start without the license file you receive in email. 

# Ubuntu 12.04 / 14.04 LTS / Debian

Run these commands so you can install Inspeqtor Pro DEBs.  Be sure to replace PROSOURCE with the value in your welcome email.

```
sudo su # become root

export PROSOURCE="REPLACE THIS LINE WITH VALUE IN YOUR WELCOME EMAIL"

echo "deb [arch=amd64] $PROSOURCE/inspeqtor-pro/apt ubuntu $(lsb_release -cs)" | tee /etc/apt/sources.list.d/inspeqtor-pro.list
wget -O /etc/apt/trusted.gpg.d/contribsys.gpg https://dl.contribsys.com/pubring.gpg
apt-get update
apt-get install -y --force-yes apt-transport-https
apt-get install inspeqtor-pro
# Place the license file in /etc/inspeqtor/license.bin
# Restart inspeqtor to run the new Pro binary
initctl restart inspeqtor
```

NB: The Inspeqtor Pro DEB packages are not distro-specific.  If you are running Debian with Upstart, you can install Inspeqtor Pro by pretending to be `ubuntu trusty` in the deb line.

# CentOS 6 with Upstart

Create `/etc/yum.repos.d/inspeqtor-pro.repo` with this content.  **Replace $PROSOURCE with the URL in your welcome email.**

```
[inspeqtor-pro]
name=Contributed Systems Inspeqtor Pro repo
baseurl=$PROSOURCE/inspeqtor-pro/yum/el/6/$basearch
repo_gpgcheck=0
gpgcheck=1
enabled=1
gpgkey=https://dl.contribsys.com/gpg.key
sslverify=1
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
```

Now run:

```
yum install inspeqtor-pro
```

# CentOS 7 with Systemd

Create `/etc/yum.repos.d/inspeqtor-pro.repo` with this content.  **Replace $PROSOURCE with the URL in your welcome email.**

```
[inspeqtor-pro]
name=Contributed Systems Inspeqtor Pro repo
baseurl=$PROSOURCE/inspeqtor-pro/yum/el/7/$basearch
repo_gpgcheck=0
gpgcheck=1
enabled=1
gpgkey=https://dl.contribsys.com/gpg.key
sslverify=1
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
```
Now run:

```
yum install inspeqtor-pro
```

# Phone Home

Inspeqtor Pro pings my server once per day to give me a rough idea of host count in use.  If you don't want this behavior, you can purchase the unlimited use license option as machines running with an unlimited use license do not phone home.

# Uninstall

Bummer, send me an email with feedback if there's something I can do to improve Inspeqtor Pro: [mike&#64;contribsys.com](mailto:mike@contribsys.com).

```
# fedora/redhat/centos
yum remove inspeqtor-pro
rm -f /etc/yum.repos.d/inspeqtor-pro.repo

# debian/ubuntu
apt-get remove inspeqtor-pro
rm -f /etc/apt/sources.list.d/inspeqtor-pro.list
```