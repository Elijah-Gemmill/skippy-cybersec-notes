# Ncat

Ncat is a general purpose network connector which allows manipulation of data across a network. It is described as a "Network Swiss Army Knife"

### Quickstart
At its simplest, Ncat can be used for reverse shell exploitation by being used as a listener with a payload pushed to the target.
To do this:

1. Start an Ncat listener on an open port with ``nc -lvnp \<port\>`` (Use 8080 if using Pwnbox, port 80 is used for web access)
2. Upload your payload to the vulnerable box, with the script directed toward the offense box IP.
3. Return to Ncat. A connection should be displayed form the vulnerable box. A terminal should be accessible.
This simple method is one of the most common initial terminal access methods on Hack the Box machines.

Note: Reverse shell scripts are available at:
https://swisskyrepo.github.io/InternalAllTheThings/cheatsheets/shell-reverse-cheatsheet/
https://gtfobins.org/