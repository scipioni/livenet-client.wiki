Livenet is a system to deploy linux (and virtual machines) on hundreds of machines. 

Specifically there is a **server** that can distribute and keep synced other machines on a local network called **clients**.

Deployment of a **complete ubuntu desktop** on a new PC, without operating system, is performed directly on it by PXE, boot CD or boot usb key in **two minutes**.

After first bootstrap, PC can **sync** itself to a **central image**. It is possible to distribute in few minutes a new software, an upgrade or a new configuration from this image to all machines in network. Central image is builded starting from an ubuntu standard distribution with all specific **software needed by an organization** and with all configuration needed by this organization (LDAP, printers, ...).

**No specific driver hardware** for machine is needed. Image is unique, not tied to hardware. Every machine has his specific video card, audio card, but image is the same.

Is it possible to manage also group of machine with a **profile**. Each profile can manage default printer for a zone for example.

Livenet can distribute also **virtual machines** and manage them with incremental binary updates. It is possible for a user to run linux desktop or a **win** desktop as simple **session** after login. This session is like a read only session where user cannot make change to guest system.


