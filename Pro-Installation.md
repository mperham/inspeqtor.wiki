Follow the directions below for your platform to install Inspeqtor Pro.

**Inspeqtor Pro will not start without the license file you receive in email.**

# Ubuntu 12.04 / 14.04 LTS

Run these commands so you can install Inspeqtor Pro DEBs.  Be sure to replace USER:PWD with the values in your welcome email.

```
sudo su # become root

export PROSOURCE="REPLACE THIS LINE WITH VALUE IN YOUR WELCOME EMAIL"

echo "deb $PROSOURCE/inspeqtor-pro/apt ubuntu $(lsb_release -cs)" | tee /etc/apt/sources.list.d/inspeqtor-pro.list
wget -O /etc/apt/trusted.gpg.d/contribsys.gpg https://dl.contribsys.com/pubring.gpg
apt-get install -y apt-transport-https
apt-get update
apt-get install inspeqtor-pro
# Place the license file in /etc/inspeqtor/license.bin
# Restart inspeqtor to run the new Pro binary
initctl restart inspeqtor
```

# Redhat / Fedora / CentOS

Place this file in `/etc/yum.repos.d/inspeqtor-pro.repo` so you can install Inspeqtor Pro RPMs.  Be sure to replace USER:PWD with the values in your welcome email.

```
[inspeqtor-pro]
name=Contributed Systems Inspeqtor Pro repo
baseurl=https://USER:PWD@dl.contribsys.com/inspeqtor-pro/yum
enabled=1
gpgcheck=1
gpgkey=https://dl.contribsys.com/gpg.key
```

Install the package!

```
yum install inspeqtor-pro
# place your license file in /etc/inspeqtor/license.bin
# restart inspeqtor to run the new Inspeqtor Pro binary
initctl restart inspeqtor || systemctl restart inspeqtor
```

# Phone Home

Inspeqtor Pro "phones home" once per day to give me a rough idea of host count in use.  If you don't want this behavior, you can purchase the site license option as machines running with a site license do not phone home.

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