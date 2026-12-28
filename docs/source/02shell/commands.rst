====================
Basic Shell Commands
====================

Now that you have a terminal open, let's put it to use. The goal of this section is to get comfortable exploring the file system. Directories (folders) contain other folders and files, all the way up to the top-level, root. A small set of commands is enough to find your way around, create what you need, and clean up after yourself.

We'll build up gradually. At each step, run the commands, look at the output, and don't be afraid to snoop around. If you get lost, you can always find your way back.

.. hint::

   Two tricks will make your life much easier from the very beginning. Press the **up arrow** on your keyboard to recall commands you already ran instead of retyping them, and press **Tab** to auto-complete file and directory names. If you type ``cd Doc`` and press **Tab**, your shell will often finish the ``Documents`` part for you.

Which shell am I using?
-----------------------

It's worth knowing which **shell** you're running. The shell is the program that reads the commands you type and carries them out. Common examples are ``bash``, ``zsh``, and ``fish``, and while they have their quirks, the basic commands we'll use work essentially the same way in all of them.

Ask your shell to identify itself:

.. code-block:: bash

   echo $0

You'll likely see something like ``/bin/bash`` or ``/bin/zsh`` in return. Just make a mental note of it — the name of your shell will also usually appear in your prompt.

.. note::

   If ``echo $0`` prints a blank line, you're most likely in ``fish``, which handles things a little differently. Ask for the version instead with ``echo $FISH_VERSION`` and you'll see a number like ``3.7.1`` — that's your giveaway.

.. note::

   If you're on *Windows* using ``PowerShell`` as we settled on earlier, ``echo $0`` won't tell you much. Instead, try ``$PSVersionTable.PSVersion``. Don't worry if the output looks verbose; we mainly wanted to confirm you're in ``PowerShell``.

Where am I?
-----------

Your terminal always has a **current directory** — it's where you're located as you type. Every command you run that deals with files will, by default, act on that directory. To find out where you are, run:

.. code-block:: bash

   pwd

``pwd`` stands for "print working directory," and it will print the full path of where you currently are. On *Linux* or *macOS* you'll probably see something like ``/home/yourname``, and on *Windows* something like ``C:\Users\yourname``.

Using ``pwd`` whenever you get disoriented is good practice to remember where you are.

What's in here?
---------------

Now that you know where you are, let's look around:

.. code-block:: bash

   ls

``ls`` stands for "list" and shows the files and directories in your current directory. Directories usually appear in a different color or with a trailing slash, depending on your setup. Try a couple of variations to get a fuller picture:

.. code-block:: bash

   ls -l

The ``-l`` flag (for "long") gives you a detailed listing with permissions, owner, size, and modification date. Don't worry about most of that for now — it's just helpful to see that flags can change a command's behavior.

.. code-block:: bash

   ls -a

The ``-a`` flag (for "all") reveals *hidden* files too. On *Linux* and *macOS*, files starting with a dot (like ``.bashrc``) are hidden by default, and ``ls -a`` will show them. This may come in handy later if we decide to modify your shell's configuration to add shortcuts (aliases) to reduce typing.

.. note::

   ``PowerShell`` users will find that ``ls`` works, but flags like ``-l`` and ``-a`` don't apply. Try ``ls -Force`` if you'd like to see hidden items. The good news is that the core commands we're learning here behave the same way in ``PowerShell``.

Moving down and up
------------------

Navigation in the shell comes down to two directions. To move *down* into a directory, use ``cd`` (for "change directory") followed by the name of the directory you want to enter:

.. code-block:: bash

   cd Documents

Run ``pwd`` again to confirm you've moved, and ``ls`` to see what's inside your new location. You can keep descending if you like:

.. code-block:: bash

   cd Projects
   ls
   cd data

To move *up* one level — back to the directory you just came from — use:

.. code-block:: bash

   cd ..

The ``..`` always refers to the parent directory, one level up the tree. So descending into a few folders and then running ``cd ..`` a few times will retrace your steps. 

Whenever you want to go straight back to your home directory (the place you start when you first open a terminal), run:

.. code-block:: bash

   cd ~

The ``~`` is shorthand for your home directory no matter where you are in the file system. A quick ``pwd`` should confirm you're home.

.. note::

   Every system ships with a different set of folders. If ``Documents``, ``Projects``, or ``data`` don't exist on yours, simply substitute any directory that ``ls`` shows you — the motion of going down and coming back up is exactly the same.

Navigating to a specific directory
-----------------------------------

Instead of walking down one directory at a time, you can jump straight to a destination by giving ``cd`` a full path. There are two kinds of paths to understand:

* An **absolute path** starts at the root of the file system and specifies every step along the way. On *Linux* and *macOS* it might look like ``/home/yourname/Projects/data``; on *Windows* like ``C:\Users\yourname\Projects\data``. Absolute paths always work, no matter where you currently are.
* A **relative path** starts from your current directory. If you're in your home directory and the folder you want is ``Projects/data``, then ``cd Projects/data`` is a relative path.

Try jumping somewhere specific with an absolute path, then confirm with ``pwd``:

.. code-block:: bash

   cd /home/yourname/Downloads

.. hint::

   This is where tab completion really shines. Type the first few characters of a path — say ``cd /home/yo`` — and press **Tab**. Your shell will complete as much as it can, and pressing **Tab** repeatedly will cycle through the options if there are several. It's faster than typing, and it saves you from typos in long paths.

Creating a directory
--------------------

Enough exploring — let's make something. Start from a known spot — your ``Documents`` directory — then use ``mkdir`` (for "make directory") to create a new directory:

.. code-block:: bash

   cd ~/Documents
   mkdir practice

Run ``ls`` to see your new directory sitting alongside everything else, and ``cd practice`` to head inside. If you'd like to create a whole chain of nested directories in one go, add the ``-p`` flag:

.. code-block:: bash

   mkdir -p scratch/2027/data

Without ``-p``, you'd have to create each level yourself, one at a time. With it, ``mkdir`` builds the entire path for you. Use ``pwd`` to see where you've ended up, and feel free to build yourself a small playground of directories to practice in — we're about to fill it with files.

Copying, moving, and removing
-----------------------------

You can't practice organizing files without a few files to organize, so let's make some quickly. Stay inside your ``practice`` directory for the next few commands — the ``touch`` command creates an empty file, and a little redirection (``>``) writes text into it:

.. code-block:: bash

   touch notes.txt
   echo "remember the data" > notes.txt

Don't worry too much about how ``echo`` or ``>`` work just yet — for now, think of it as shoving the text on the left into the file on the right. Run ``ls`` and you should see ``notes.txt`` listed.

With something to work with, we can learn the three commands you'll use constantly: copy, move, and delete.

**Copy** a file with ``cp``, giving it a source and a destination:

.. code-block:: bash

   cp notes.txt notes-backup.txt

Run ``ls`` and you'll now see both files. To copy a whole directory, you need the ``-r`` flag (for "recursive"), which tells ``cp`` to bring everything inside along:

.. code-block:: bash

   cp -r scratch scratch-backup

**Move** files and directories with ``mv`` (for "move"). This one command does two jobs: it relocates a file to a new location, and it renames a file when the destination is just a new name:

.. code-block:: bash

   mv notes.txt journal.txt
   mv journal.txt scratch/

The first command renames ``notes.txt`` to ``journal.txt``; the second moves it into the ``scratch`` directory. Use ``ls`` and ``cd`` to follow along and watch where it ends up.

**Delete** files with ``rm`` (for "remove"):

.. code-block:: bash

   rm notes-backup.txt

An empty directory can be removed with ``rmdir`` — let's make one just to watch it go. A directory that still has content inside, however, needs the recursive flag:

.. code-block:: bash

   mkdir empty-directory
   rmdir empty-directory
   rm -r scratch-backup

.. warning::

   Deleting from the command line is **permanent**. There is no recycle bin or trash folder to fish files out of later, and ``rm -r`` will remove a directory and everything inside it without asking. Before you run a delete command, it's a genuinely good habit to run ``pwd`` to confirm where you are and ``ls`` to confirm what's about to be affected. When in doubt, leave it alone — you can always come back to it.

Reading a file with cat
-----------------------

Once you have a file, the simplest way to look at its contents is ``cat`` (for "concatenate"). Remember the file we renamed and tucked into ``scratch`` earlier? Let's read it (still from inside ``practice``):

.. code-block:: bash

   cat scratch/journal.txt

It prints the contents of the file straight to the terminal. ``cat`` also works on files that already exist on your system — have a look at the list of network addresses your computer knows about (on *Windows*, the same file lives at ``C:\Windows\System32\drivers\etc\hosts``):

.. code-block:: bash

   cat /etc/hosts

And because ``cat`` really does mean "concatenate," you can hand it several files at once and it will print them one after another, as if they'd been stitched together. Make two tiny files and try it:

.. code-block:: bash

   echo "one" > first.txt
   echo "two" > second.txt
   cat first.txt second.txt

.. note::

   Good news for *Windows* users: ``cat`` works in ``PowerShell`` too. It's an alias for ``Get-Content``, which does the same job.

Clean up
------------------

Let's get rid of the practice files and directories we created, so they don't clutter up your system and cause confusion. Assuming the practice directory was created in the Documents folder, run:

.. code-block:: bash

   cd ~/Documents
   rm -r practice

Where we're headed
------------------

Take a moment to appreciate what you can do now. You can find out which shell you're in, locate yourself in the file system, see what's around you, move in any direction, create directories, copy and move and clean up files, and read their contents. That's the working vocabulary of the command line.

In the next section we'll put these skills to use connecting to a remote computer — where the same commands, the same navigation, and the same habits will apply.
