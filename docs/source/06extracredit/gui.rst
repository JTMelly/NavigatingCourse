==========
Test a GUI
==========

Want to test drive a different desktop environment? You've already got a virtual machine up and running (if you haven't stopped and deleted it yet) so why not connect to it like a remote desktop for fun? Again, there are already instructions out there on how to accomplish this, so we'll only include a basic outline below. For the best resource, check out the `official tutorial <https://canonical.com/multipass/docs/stable/how-to-guides/customise-multipass/set-up-a-graphical-interface/#how-to-guides-customise-multipass-set-up-a-graphical-interface>`_ from *Canonical*.

.. hint::

   It's possible to test drive distributions besides just *Ubuntu*, but you'll have to search around for instructions. There are many options out there, it's just a matter of searching for the right resources.

General Outline
------------------

* Access your running instance with the default account using ``multipass shell fakehpc``.
* Refresh package lists with ``sudo apt update``.
* Install both **ubuntu-desktop** and **xrdp** from the **apt** repository with ``sudo apt install ubuntu-desktop xrdp``
* Set the default account password with ``sudo passwd ubuntu``.
* ``exit`` the shell.
* If you can't remember your IP address rerun ``multipass info`` or ``multipass ls``.
* Use your IP address, username "ubuntu," and newly-set password to connect with a remote desktop client.

.. hint::

   If you're already on *Linux*, you'll probably connect to your "remote" desktop with something like `Remmina <https://remmina.org/>`_ and *remmina-plugin-rdp*. On a *Mac*, look for the *Windows App* (formerly *Microsoft Remote Desktop*). On a *Windows* computer look around for "Remote Desktop Connection" and, if given the option, choose "XOrg" session type. 

.. warning::

   Please do not do this on your institution's real HPC. We're only doing this for fun now on our fake remote cluster before we tear it down... 