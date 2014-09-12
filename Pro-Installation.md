Follow the directions below for your platform to install Inspeqtor Pro.

**Inspeqtor Pro will not work without the license file you receive in email.**

# Ubuntu / Debian

1. Add the Contributed Systems repository with URL provided in your email:

  `sudo apt-add-repository 'deb <URL> all non-free'`
2. Install the package:

  `sudo apt-get install inspeqtor-pro`
3. Place the license file in `/etc/inspeqtor/license.bin`
4. Restart Inspeqtor:

  `sudo initctl restart inspeqtor`

# Redhat / Fedora / CentOS

Coming as soon as someone helps me with RPM creation.  If you know RPMs well, take a look at the Inspeqtor `build_rpm` Makefile target and improve it!

# Phone Home

Inspeqtor Pro "phones home" once per day to give me a rough idea of host count in use.  If you don't want this behavior, you'll need to purchase the site license option.  Machines running on a site license do not phone home.