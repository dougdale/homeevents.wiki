# Installation Tips for homeevents

## Shared library for openzwave

homeevents uses [node-openzwave-shared](https://github.com/OpenZWave/node-openzwave-shared) which, in turn, uses the [open-zwave library](https://github.com/OpenZWave/open-zwave). node-openzwave-shared uses (as the name indicates) a shared library for open-zwave.

After installing open-zwave on Ubuntu 14.04, node-openzwave-shared could not find the shared library. The installation of open-zwave had put the shared library in /usr/local/lib64 and that was not in the list of directories where the OS was looking for share libraries. 

This can be solved by editing /etc/ld.so.conf.d/x86_64-linux-gnu.conf and adding a line for /usr/local/lib64 then running ```sudo ldconfig``` (whether that was the right .conf file to edit is debatable, but it worked).