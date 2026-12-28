===========
Cleaning Up
===========

So far this course has been about building things: a virtual machine, a shell habit, an SSH session, a scheduler, a script. This last section is about the opposite. When you're finished, your computer should look exactly the way it did before you started — no virtual machine humming in the background, no service starting itself at boot, no *Multipass* left behind, no stray course files sitting in your ``Downloads`` folder.

We promised early on that we'd do our best to clean everything up at the end of the course. This is how.

What you'll need
----------------

* A terminal on your own computer — not an SSH session into the cluster. Everything here happens on the machine in front of you, on all three platforms.
* Administrator (or ``sudo``) rights. You'll be stopping services and removing software, so the system will want to see a password or a confirmation before anything dramatic happens.
* A few minutes, and the patience to read each prompt before you press **Enter**.

.. warning::

   Deleting is **permanent**. When the instances go, everything inside them goes too: files in ``/home/shared``, your ``practice`` directory from the shell chapter, anything you created on the cluster. If there's anything you want to keep, copy it off first — close any open SSH session and run a plain ``scp`` from your own machine, exactly the way you moved files in the SSH chapter.

Stopping the instances
----------------------

The cluster is still out there — or it may already be stopped, if you shut things down mid-course. Either way, start by taking stock. On your own machine, run:

.. code-block:: bash

   multipass list

You'll get back something like this:

.. code-block:: text

   Name      State     Address       Disk Usage
   fakehpc   Running   xxx.xxx.xx.x  1.9GB

One instance — our old friend ``fakehpc`` — still holding a chunk of your disk. Ask *Multipass* to stop it:

.. code-block:: bash

   multipass stop --all

.. code-block:: text

   Stopped 1 instance.

Stopped is not deleted: the instance still exists, it's just not running. Deleting happens in two steps, and the first one is reversible. Take the step:

.. code-block:: bash

   multipass delete --all

*Multipass* asks you to confirm before it does anything — answer **y**. The instance is now marked as deleted: it no longer runs, but ``multipass recover`` could still bring it back if you changed your mind. When you're sure, make it final:

.. code-block:: bash

   multipass purge

``purge`` takes no arguments — it permanently removes everything marked as deleted, and there's no output at all. When the prompt returns, the disk space is yours again. Confirm it:

.. code-block:: bash

   multipass list

.. code-block:: text

   No instances found.

Stopping the daemon
-------------------

The instances are gone, but the *Multipass* daemon — the background service that does the actual work — may still be running, and on some systems it starts itself at boot. You can skip ahead to the uninstall: removing the application stops the daemon anyway. But if you'd like to shut it down first, and confirm that nothing on your system depends on it before you commit, here's how on each platform.

Linux
+++++

On *Linux*, *Multipass* runs as a snap service called ``multipass.multipassd``. Have a look at it:

.. code-block:: bash

   snap services multipass

.. code-block:: text

   Service                Startup   Current   Notes
   multipass.multipassd   enabled   active

*Enabled* means it starts at boot; *active* means it's running right now. Stop it and keep it stopped:

.. code-block:: bash

   sudo snap disable multipass

macOS
+++++

On *macOS*, the daemon is a launchd job. Unload it:

.. code-block:: bash

   sudo launchctl unload /Library/LaunchDaemons/com.canonical.multipassd.plist

Windows
+++++++

On *Windows*, open a *PowerShell* window **as an administrator** — right-click the Start button and choose **Windows Terminal (Admin)**, then type ``powershell`` — and look at the service:

.. code-block:: powershell

   Get-Service Multipass

.. code-block:: text

   Status   Name        DisplayName
   ------   ----        -----------
   Running  Multipass   Multipass Service

Stop it:

.. code-block:: powershell

   Stop-Service Multipass

Uninstalling Multipass
----------------------

With the daemon quiet and the instances gone, the only thing left is *Multipass* itself. This is the step you can't undo — but it's also the step you came here for. Follow the instructions for your platform.

Linux
+++++

Removal is one command:

.. code-block:: bash

   sudo snap remove --purge multipass

.. note::

   The ``--purge`` matters. Without it, ``snapd`` keeps a snapshot of everything — instances, images, keys — for 31 days, quietly sitting on your disk. With it, the data goes at the same time as the application.

macOS
+++++

First quit the menu-bar app: click the *Multipass* icon in the menu bar and choose **Quit**. Then run the official uninstall script:

.. code-block:: bash

   sudo sh "/Library/Application Support/com.canonical.multipass/uninstall.sh"

The script removes the application, the daemon, and the command-line tool. When it asks whether to delete your VMs and daemon data, answer **Yes** — that's the whole point of today.

Windows
+++++++

Uninstall *Multipass* like any other application: open **Settings**, go to **Apps** → **Installed apps**, find *Multipass* in the list, select **Uninstall**, and confirm. When the uninstaller asks whether to remove all data, answer **Yes**.

Sweeping up the leftovers
-------------------------

Uninstallers do their best, but "best effort" occasionally leaves crumbs — plus a few course files that were never *Multipass*'s to remove. Time for a sweep.

Linux
+++++

With ``--purge``, ``snapd`` leaves nothing behind — no snapshot, no data directory. Look anyway:

.. code-block:: bash

   ls /var/snap/multipass ~/snap/multipass 2>/dev/null

No output is what you want; the ``2>/dev/null`` simply silences the "no such file" complaints so the answer is easy to read.

macOS
+++++

The uninstall script misses a few spots on occasion. Search for them:

.. code-block:: bash

   sudo find ~/Library /var/root/Library /Library -iname 'multipass*' 2>/dev/null

It may print nothing at all — then you're done. If it does list paths, read every one of them before you delete: each should contain ``multipass`` in its name, and ``rm`` is exactly as permanent as you remember from the shell chapter.

Windows
+++++++

Open *File Explorer* and look for any of these three folders; delete whichever remain:

* ``C:\ProgramData\Multipass`` — images and virtual disk files
* ``C:\Program Files\Multipass`` — the program itself
* ``C:\Users\<you>\AppData\Local\Multipass`` — per-user leftovers, usually empty

Your course files
+++++++++++++++++

Finally, the files this course left on your own machine. No uninstaller will touch them — they were never *Multipass*'s. ``fake-hpc-init.yaml``, the template you downloaded during setup, most likely sits in your ``Downloads`` folder. The *scp* exercises left ``hello.txt``, ``hello-back.txt``, and a ``scp-test`` directory in whatever folder you were standing in at the time.

To remove the ones in ``Downloads``:

.. code-block:: bash

   cd ~/Downloads
   rm -f fake-hpc-init.yaml hello.txt hello-back.txt

The ``-f`` (for "force") keeps missing files from producing errors, so it's safe to run even if some of them are already gone. Hunt down the *scp* leftovers in the directory where you ran those exercises and remove them the same way — on *Windows*, *File Explorer* does the job just as well.

Checking your work
------------------

How do you know you're finished? Each platform has its own way of saying *nothing here*.

On *Linux* and *macOS*, the simplest check is trying the command again:

.. code-block:: bash

   multipass version

.. code-block:: text

   bash: multipass: command not found

On *macOS* you can also make sure no process or login item survived:

.. code-block:: bash

   pgrep -il multipass
   launchctl list | grep -i multipass

Neither command prints anything, and no output is exactly the answer you're looking for.

On *Windows*:

.. code-block:: powershell

   Get-Service Multipass

.. code-block:: text

   Get-Service : Cannot find any service with service name 'Multipass'.

An error message has never been so welcome.

Until next time
---------------

Take stock one final time. You started this course by building a virtual machine, learned to find your way around a file system from the command line, tunneled into that machine with nothing but a username and a password, handed work to a scheduler you can't see, wrote a program that runs unattended, and then took the whole thing apart again — leaving your computer exactly as you found it.

What you carry with you is the part that matters: how to navigate a file system, how to log in to a machine you can't see, how to hand work to a scheduler, and how to write a program that runs without you watching. On a real cluster the commands are identical, the etiquette is the same, and the stakes are simply bigger. Wherever you run commands next — a university, a lab, a job — you already speak the language.

That's the course. Well navigated.
