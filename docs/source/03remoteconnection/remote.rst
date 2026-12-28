===================
Connecting with SSH
===================

So far, every command you've typed has run on your own computer. Now we'll take the leap this course is named for and start running commands on *someone else's* machine. In our case that machine is the *Multipass* virtual machine you launched during setup, standing in for a high performance computing cluster.

The tool we'll use is *SSH*, which stands for "Secure Shell." Think of it as an encrypted tunnel between your computer and the remote one: everything you type, and everything the remote machine sends back, is scrambled so that anyone snooping on the network can't read along. Opening the tunnel takes just three pieces of information.

What you'll need
----------------

Before you connect, gather these three things:

* **Username** — your team name, such as ``teamone``.
* **IP address** — the address you made a note of from ``multipass info`` during setup.
* **Password** — your team password.

.. hint::

   Lost the IP address? Open a terminal on your own machine and run ``multipass info`` again — the address is listed under ``IPv4`` for your instance.

.. note::

   If you've ever been given an account on a university cluster, this is exactly the trio of details that lands in your inbox: a username, the address of the machine, and a password. Nothing more exotic than that is required to get started.

Making the connection
---------------------

Open a terminal on your own machine — the connection is made *from* here — and run ``ssh``, followed by your username, an ``@``, and the address of the machine you want to reach:

.. code-block:: bash

   ssh teamone@xxx.xxx.xx.x

Replace ``teamone`` with your team username and those numbers with the IP address you noted. The shape of the command is always the same: ``ssh username@ip-address``.

The very first time you connect to a machine, your computer stops to ask whether it can trust the one it's about to talk to:

.. code-block:: text

   The authenticity of host 'xxx.xxx.xx.x' can't be established.
   XXXXXXX key fingerprint is: XXXXXX:XXXXXX0123456789.
   This key is not known by any other names.
   Are you sure you want to continue connecting (yes/no/[fingerprint])?

Type ``yes`` and press **Enter**. This is a one-time handshake: your computer memorizes the remote machine's "fingerprint" so that in future sessions it can tell the real machine from an impostor. You'll only see this question again if the machine is rebuilt from scratch.

Next comes the password prompt:

.. code-block:: text

   (teamone@xxx.xxx.xx.x) Password:

.. warning::

   **Nothing will appear as you type your password.** No dots, no asterisks, not even a moving cursor — this is deliberate, so that onlookers can't tell how long your password is. It can feel like the terminal has frozen, but it hasn't. Type your password anyway, then press **Enter**. If it's rejected, double-check that you're using your team password (passwords are case sensitive) and try again.

.. note::

   Windows users: ``ssh`` is built into Windows 10 and 11 and works just as well in ``PowerShell``. Every command in this chapter is the same there.

You're in
---------

When the password is accepted, your prompt changes — it now shows your username and the name of the remote machine. You're still typing in the same window, but from here on every command runs on the remote machine, while your laptop simply displays the output.

Introduce yourself to your new surroundings:

.. code-block:: bash

   whoami
   hostname

Your username and the machine's name should come back. Now let's look around, and here's the lovely part: **everything you learned in the previous chapter still applies.** The remote machine has a shell too, with the same ``pwd``, ``ls``, ``cd``, and ``cat`` commands you already know. Try:

.. code-block:: bash

   pwd
   ls
   cat /etc/os-release

The first two show you a file system that isn't yours — on a fresh Linux account you likely won't see the familiar Desktop and Documents folders. The last command reveals why:

.. code-block:: text

   NAME="Ubuntu"
   VERSION="24.04.5 LTS (Noble Numbat)"

Even if your laptop runs *macOS* or *Windows*, you are now issuing commands to *Ubuntu*. Take a moment to appreciate the leap.

One more stop before we move on. Your course template created a directory for teams to share, right beside your team's home directory. The ``-d`` flag tells ``ls`` to show a directory itself rather than what's inside it:

.. code-block:: bash

   ls -ld /home/shared

You'll see a line like this:

.. code-block:: text

   drwxrwsr-x 2 root fakehpcusers 4096 Mar 14 15:92 /home/shared

That line tells a small story: ``/home/shared`` belongs to the ``fakehpcusers`` group — a group that every team account is part of — and its permissions let each member drop files in and read what others have left. A tiny taste of how collaboration works on a shared cluster. It holds exactly one file for now — a sample script you'll meet in a later chapter — and it's waiting for your team to add to it.

.. note::

   Everything you create in this session lives on the *remote* machine. A file born here will not appear on your laptop — not until you learn to move it, which is exactly what we'll do next.

Logging off
-----------

When you're done exploring, close the connection:

.. code-block:: bash

   exit

The session ends and your prompt returns to your local machine — a quick ``pwd`` will show you back in your own home directory. Nothing is lost: you can reconnect whenever you like with the same ``ssh`` command as before.

Copying files with scp
----------------------

Commands now run on the remote machine, but files don't teleport. To move them we'll use ``scp`` — short for "secure copy" — which shuttles files over the same kind of encrypted tunnel *SSH* uses. Its shape will feel familiar if you remember ``cp`` from the last chapter: first the thing you're copying, then where it's going.

The one new wrinkle is the colon. The rule is:

**Anything after the colon lives on the remote machine; everything else is local.**

Think of the colon as the border between the two computers. With that rule in mind, the commands read almost like English.

Sending a file (your machine to remote)
+++++++++++++++++++++++++++++++++++++++

First, make something to send. On your *local* machine, create a small file:

.. code-block:: bash

   echo "hello from my laptop" > hello.txt

Then push it across the border:

.. code-block:: bash

   scp hello.txt teamone@xxx.xxx.xx.x:~/

Read that slowly: copy ``hello.txt`` into ``teamone``'s home directory on ``xxx.xxx.xx.x``. You'll be asked for your password once more — every new connection does that.

To confirm the file arrived, log back in and look:

.. code-block:: bash

   ssh teamone@xxx.xxx.xx.x
   ls
   cat hello.txt

There's the file you made on your laptop, contents and all. You've just moved data across a network connection.

.. hint::

   Continually connecting and disconnecting can get tedious. Your terminal emulator might allow multiple tabs or windows open simultaneously. Just use one for your local machine and one for the remote connection. We don't have time to get into it in this course, but if you're interested in building aura points, consider looking into "multiplexors."

Fetching a file (remote to your machine)
++++++++++++++++++++++++++++++++++++++++

The trip home is the same command with the sides swapped: the remote path — the one wearing the ``user@ip-address:`` prefix — comes first, and the local destination comes second. Log out with ``exit`` so that you're standing on your own machine, then run:

.. code-block:: bash

   scp teamone@xxx.xxx.xx.x:~/hello.txt ./hello-back.txt

The ``./`` is shorthand for "the directory I'm standing in right now," so this drops a copy called ``hello-back.txt`` beside your original. Check its contents:

.. code-block:: bash

   cat hello-back.txt

Copying directories
+++++++++++++++++++

Directories travel the same way, with one addition: the ``-r`` flag you already know from ``cp``, meaning "bring everything inside along." Build a small folder to play with:

.. code-block:: bash

   mkdir scp-test
   echo "one" > scp-test/one.txt
   echo "two" > scp-test/two.txt
   scp -r scp-test teamone@xxx.xxx.xx.x:~/

Then fetch the whole thing back under a different name:

.. code-block:: bash

   scp -r teamone@xxx.xxx.xx.x:~/scp-test ./scp-test-back
   ls scp-test-back

.. hint::

   Read every ``scp`` command the way you read ``cp``: what you're copying, then where it's going. The only question is which side of the border each path sits on — if it starts with ``teamone@xxx.xxx.xx.x:``, it belongs to the remote machine; if it doesn't, it's home.

.. note::

   Each ``scp`` opens its own connection, so you'll type your password again for every copy. That is simply the price of logging in with a password. In the real world most people eventually switch to "key-based" authentication, which proves your identity automatically and skips the password prompts — but that's a story for another day. Passwords are doing just fine for us today.

.. note::

   Windows users: ``scp`` ships with the same OpenSSH package as ``ssh``, so every command in this section works in ``PowerShell`` unchanged.

Where we're headed
------------------

Take stock of what you can do now. You can log in to a distant machine with nothing but a username, an IP address, and a password; look around it with the very commands you use at home; log off cleanly; and move files and folders in both directions over an encrypted connection. That is the daily bread of anyone who works with a cluster.

Next, we'll go a step further: instead of watching the remote machine while we drive it, we'll hand it jobs to run on its own — and come back for the results.
