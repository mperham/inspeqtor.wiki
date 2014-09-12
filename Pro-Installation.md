Follow the directions below for your platform to install Inspeqtor Pro.

**Inspeqtor Pro will not work without the license file you receive in email.**

# Ubuntu / Debian

Inspeqtor Pro is not distro-specific so the DEB repository URL might look unusual to you.

```
apt-get install -y apt-transport-https
apt-add-repository 'deb <URL> all non-free'
apt-get install inspeqtor-pro
# Place the license file in /etc/inspeqtor/license.bin
initctl restart inspeqtor
```

# Redhat / Fedora / CentOS

Coming as soon as someone helps me with RPM creation.  If you know RPMs well, take a look at the Inspeqtor `build_rpm` Makefile target and improve it!

# Phone Home

Inspeqtor Pro "phones home" once per day to give me a rough idea of host count in use.  If you don't want this behavior, you'll need to purchase the site license option.  Machines running on a site license do not phone home.