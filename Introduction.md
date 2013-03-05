Livenet is a system for linux (and virtual machines) deployment on hundreds of machines. This [fat client](http://en.wikipedia.org/wiki/Fat_client) system operates both in diskful or diskless mode.

Specifically there is a **server** that can distribute and keep synced other machines on a local network called **clients**. Server is **not critical** and has not to be a powerful machine (the opposite of terminal server). We need only on first install on a new PC and to distribute changes or upgrades.

Deployment of a **complete Ubuntu desktop** on a new PC, without operating system, is performed directly using PXE, boot CD or boot usb key in **two minutes**.

After first bootstrap, PC can **sync** itself to a **central image**. It is possible to distribute in few minutes a new software, an upgrade or a new configuration from this image to all machines in the network. The central image is builded starting from an Ubuntu standard distribution. In this distribution we can install all specific **software needed by an organization** and set all the necessary configuration (LDAP, printers, ...).

**No specific driver** is needed. Every machine has its own specific hardware (video card, audio card), whereas the system image is unique.

Is it also possible to manage group of machines with a **profile**. Each profile can manage for example the default printer for a zone.

Livenet can distribute also **virtual machines** and manage them with incremental binary updates.  After login a user can run Linux desktop or a **Win** desktop **session**. This session is like a read only session where user cannot make change to guest system.

Livenet is heavily based on a **standard [Ubuntu](http://www.ubuntu.com/)** system. Standards are preserved and Livenet simply add some features. For example, the image to be distributed can be built complete with all the necessary software and configurations to a certain organization or school using traditional debian skills.
