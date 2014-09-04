Follow the directions below for your platform to install Inspeqtor Pro.

**Inspeqtor Pro will not work without the license file you receive in email.**

# Ubuntu / Debian

1. Add the Contributed Systems repository:

  `sudo apt-add-repository 'deb http://dl.contribsys.com/software trusty non-free`
2. Install the package:

  `sudo apt-get install inspeqtor-pro`
3. Place the license file in `/etc/inspeqtor/license.bin`
4. Restart Inspeqtor:

  `sudo sv restart inspeqtor`

# Redhat / Fedora / CentOS

Coming as soon as someone helps me with RPM creation.  If you know RPMs well, take a look at the Inspeqtor `build_rpm` Makefile target and improve it!