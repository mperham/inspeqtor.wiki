Follow the directions below for your platform to install Inspeqtor Pro.  

**Please note:**

* These binaries only support Linux 64-bit servers.
* Inspeqtor Pro requires a license to use in production. 

Place the license.bin file you receive in your email at `/etc/inspeqtor/license.bin`.

## Ubuntu 12.04 and 14.04

(really any Debian system using Upstart)

```
curl -L https://bit.ly/InspeqtorProDEB | sudo bash
sudo apt-get install inspeqtor-pro
```

## CentOS 6.5 and 7

```
curl -L https://bit.ly/InspeqtorProRPM | sudo bash
sudo yum install -y nc inspeqtor-pro
```

Inspeqtor Pro requires a 64-bit install of Linux 3.0+ (CentOS 6.5's pre-3.0 kernel is supported as a special case).  I test on CentOS 7 and Ubuntu 14.04 LTS servers.  Inspeqtor Pro binaries are available via [packagecloud.io](https://packagecloud.io/contribsys/inspeqtor).  Many thanks to them for running a great, free service for Open Source projects!

Now continue the [Getting Started](https://github.com/mperham/inspeqtor/wiki#getting-started) steps to configure and optimize Inspeqtor Pro for your system.