Livenet is a system to deploy linux (and virtual machines) on hundreds of machines. 

Specifically there is a **server** that can distribute and keep synced other machines on a local network called **clients**.

Deployment of a **complete ubuntu desktop** on a new PC, without operating system, is performed directly on by PXE, boot CD or boot usb key on PC in **two minutes**.

After first bootstrap, PC can **sync** itself to a **central image**. It is possible to distribute in few minutes a new software, an upgrade or a new configuration from this image to all machines in network. Central image is builded starting from an ubuntu standard distribution with all specific **software needed by an organization** and with all configuration needed by this organization (LDAP, printers, ...).

**No specific driver hardware** for machine is needed. Image is unique, not tied to hardware. Every machine has his specific video card, audio card, but image is the same.

Is it possible to manage also group of machine with a **profile**. Each profile can manage default printer for a zone for example.

Livenet can distribute also **virtual machines** with incremental binary updates. Is is possible for a user to run linux desktop or a **win** desktop as simple work session after login.


