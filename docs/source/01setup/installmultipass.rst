=================
Install Multipass
=================

We'll use a program called(`Multipass <https://canonical.com/multipass>`_) to create a virtual machine on your personal computer. We decided to use this tool because it should only take a couple of minutes to install and launch, and because the experience should be similar no matter what operating system you use.

The following instructions should provide the basic information needed to get the software installed. If in doubt, follow the most up-to-date installation instructions `here <https://canonical.com/multipass/install>`_.

Linux
------------------

Linux installation uses `snaps <https://snapcraft.io/docs/tutorials/install-the-daemon/>`_.

If **snaps** are set up, use: ``sudo snap install multipass``.

Mac
----------------

Download and run the `macOS installer <https://canonical.com/multipass/install>`_.

Windows
----------------

* First, run to the nearest open window and yell "I don't like fun!"
* Do a bunch of mindfulness exercises, then come back with a renewed sense of purpose.
* Download the `Windows installer <https://canonical.com/multipass/install>`_ from *Canonical*.

.. note::

   The *Windows* installer *should* be beyond version 1.17 by now, saving extra headache.

* Make sure "virtualization" is enabled for your PC.
    - Open **Task Manager** (`Ctrl + Shift + Esc`) → **Performance** → **CPU** and confirm **Virtualization: Enabled**. 
    - If you don't have virtualization enabled, `enable Intel VT-x or AMD-V in UEFI/BIOS <https://support.microsoft.com/en-us/windows/experience/enable-virtualization-on-windows>`_ (hopefully not necessary).

.. image:: ../_static/taskmanager.png

* Open *Powershell* as administrator and run:

.. code-block:: bash

   Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -NoRestart

* Restart your computer.
* Open *Powershell* as administrator again and run (substituting the true installer path):

.. code-block:: bash

   msiexec.exe /i "C:\Path-to-installer\multipass-1.17.2+win-win64.msi"

* Choose all the default options to finish installation.

.. warning::

   These installation instructions were tested in late 2026 on *Windows 11 Home Edition*. We'll do our best to update, if needed, as the live course approaches.