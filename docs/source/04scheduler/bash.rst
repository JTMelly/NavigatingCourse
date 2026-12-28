====================
Writing Bash Scripts
====================

Everything you've typed so far, you've typed yourself, one command at a time. A **script** flips that around: you write the commands down once, in a file, and from then on the computer runs them for you — in order, unattended, as many times as you like. On a cluster, this is also how you leave instructions for the scheduler. The ``#SBATCH`` header we'll meet shortly is just a script's way of describing what it needs before it asks to run.

The goal of this chapter is modest and practical: build a small script of your own, from a blank file to a finished job, and watch it do real work on the cluster while you check in on it.

What you'll need
----------------

* An *SSH* session open on the cluster, logged in with your team's user account, e.g., ``teamone``, ``teamtwo``, and so on. (For now we'll use ``teamone`` for our examples, just swap in your team's user ID as needed.)
* A spot to work: your ``scripts`` directory. Confirm you're there with ``pwd`` — if you're somewhere else, ``cd ~/scripts`` will bring you back.
* Something to edit text with. Any editor will do, but the *nano* editor is already installed on the cluster and is friendly enough for a first meeting:

.. code-block:: bash

   nano cycles.sh

If you follow along with that command, you'll open a brand-new, empty file called ``cycles.sh``. Type your lines in, press **Ctrl+O** then **Enter** to save, and **Ctrl+X** to exit. We'll build this file one piece at a time, so don't worry about having the whole thing ready — just reopen it (``nano cycles.sh``) whenever there's something new to add.

.. hint::

   Remember **Ctrl+O** to save and **Ctrl+X** to exit *nano*. The editor will ask if you want to overwrite the file's previous state. Just select **Yes** and press **Enter** to confirm. Use **Ctrl+C** to cancel if you change your mind and don't want to save or **Ctrl+G** to get help.

.. note::

   ``cycles.sh`` is just a name — ``myjob.sh`` or ``experiment.sh`` work just as well. The convention of ending shell scripts with ``.sh`` is a courtesy to future readers (and to yourself in six months): it says "this file contains commands, open me in a terminal."

Your first script
-----------------

A shell script starts with a special first line called the **shebang**. It tells the system which shell should read the rest of the file:

.. code-block:: bash

   #!/bin/bash

That ``#!`` isn't a typo or a hashtag — it's the shebang, and every shell script begins with one. Beneath it, add a line of ordinary text (back in *nano*) to print:

.. code-block:: bash

   #!/bin/bash
   echo "Hello! This line came from a script."

Save the file, then hand it to the shell:

.. code-block:: bash

   bash cycles.sh

.. code-block:: text

   Hello! This line came from a script.

That's the whole trick. A script is nothing more exotic than **a text file of commands, read from top to bottom** — the same ``echo`` you used back in the shell chapter, except now you don't have to type it each time. Run ``bash cycles.sh`` again and it runs again, exactly the same, forever. Change the text, save, run — the loop of writing programs in miniature.

.. note::

   You could also make the script directly executable with ``chmod +x cycles.sh`` and then run it as ``./cycles.sh``. The ``./`` matters: it means "the script in my current directory," because the shell doesn't look in your current directory for commands by default. We won't need this trick today — ``sbatch`` is perfectly happy to run a plain, non-executable file — but you'll see the pattern often, so it's worth recognizing.

Saying where you are
--------------------

A script that announces its surroundings is easier to trust than one that silently does its work. Let's tell whoever reads our output where things live. Replace your ``echo`` line with:

.. code-block:: bash

   #!/bin/bash
   echo "This is your home directory: $HOME"
   echo "This is the current working directory: $PWD"
   echo "The output and error files for this job are written to $PWD."

Run it again:

.. code-block:: bash

   bash cycles.sh

.. code-block:: text

   This is your home directory: /home/teamone
   This is the current working directory: /home/teamone/scripts
   The output and error files for this job are written to /home/teamone/scripts.

The ``$HOME`` is a **variable** — a named piece of text the shell keeps for you. Whenever bash sees ``$HOME``, it swaps in your home directory's full path before printing. That's why you got ``/home/teamone`` (or your own team name) without typing it: the shell already knew, and a good script asks instead of hard-coding. Similarly, ``$PWD`` is the variable for the current working directory. The quotes around the text matter too — they let the message contain spaces and ``$`` signs without confusing bash.

Writing to the shared directory
-------------------------------

So far our script only *prints* things, which is useful but not collaborative. Now let's have it write a file — and not just any file: one in ``/home/shared``, the team directory you spotted back in the *SSH* chapter, where every account on the cluster can read what everyone else has left.

Add these two lines to your script:

.. code-block:: bash

   echo "This is the shared directory: /home/shared" > /home/shared/$USER-cycles.txt
   echo "A file named $USER-cycles.txt was created here by your job." >> /home/shared/$USER-cycles.txt

Two things to unpack:

* ``$USER`` is another of those handy variables — your username — so the file ends up named ``teamone-cycles.txt``, ``teamtwo-cycles.txt``, and so on. Every team gets their own file, and nobody accidentally overwrites anybody else's work.
* The ``>`` at the end of the first line is the same redirect you met in the shell chapter: it points the text into a file. The second line uses ``>>``, which *appends* — it adds to the end of the file instead of starting over. That's the difference: ``>`` writes, ``>>`` continues.

Run the script, then look at what it made:

.. code-block:: bash

   bash cycles.sh
   cat /home/shared/$USER-cycles.txt

Written straight to your screen:

.. code-block:: text

   This is your home directory: /home/teamone
   This is the current working directory: /home/teamone/scripts
   The output and error files for this job are written to /home/teamone/scripts.

Written to the text file in the shared directory:

.. code-block:: text

   This is the shared directory: /home/shared
   A file named teamone-cycles.txt was created here by your job.

.. note::

   Because ``/home/shared`` belongs to the ``fakehpcusers`` group with permissions that let members write *and* read, the file you just created is visible to every other team — and theirs is visible to you. Because we're just simulating a virtual cluster on your PC, you won't find anybody else's files here. If this were a real university cluster, you might find files from other teams saved here.

Waiting around
--------------

Real jobs aren't instantaneous — they grind away for minutes or hours while the researcher does something else. Our demo needs the same quality, or you'll never get a chance to see it mid-flight in ``squeue``. The tool for this is ``sleep``, which does exactly what it sounds like: pauses for a number of seconds.

Add a wait and a progress line to the end of your script:

.. code-block:: bash

   echo "Waiting 30 seconds before the first cycle..."
   sleep 30
   echo "cycle 1 completed..."

Run it and you'll feel the pause — half a minute of nothing, then the confirmation. That silence *is* the job working. On the cluster, those gaps are where the scheduler earns its keep: while your job sleeps, *SLURM* keeps the books, and nobody has to sit at the terminal watching.

A few more cycles
-----------------

One cycle is a proof of concept; three give you a job worth checking in on. Add two more waits after the first cycle — each followed by its own completion line, so the script leaves a trail as it goes:

.. code-block:: bash

   sleep 60
   echo "cycle 2 completed..."
   echo "cycle 2 completed." >> /home/shared/$USER-cycles.txt

   sleep 60
   echo "cycle 3 completed..."
   echo "cycle 3 completed." >> /home/shared/$USER-cycles.txt

The first cycle's progress goes to the job's output file (via ``echo``'s default destination), while cycles 2 and 3 also get appended to the shared file — so your team can watch the job advance even if they're not the one who submitted it. Finish with a clear sign-off:

.. code-block:: bash

   echo "All cycles complete. Job finished!"

Your script should now look like this, start to finish:

.. code-block:: bash

   #!/bin/bash
   echo "This is your home directory: $HOME"
   echo "This is the current working directory: $PWD"
   echo "The output and error files for this job are written to $PWD."

   echo "This is the shared directory: /home/shared" > /home/shared/$USER-cycles.txt
   echo "A file named $USER-cycles.txt was created here by your job." >> /home/shared/$USER-cycles.txt

   echo "Waiting 30 seconds before the first cycle..."
   sleep 30
   echo "cycle 1 completed..."

   sleep 60
   echo "cycle 2 completed..."
   echo "cycle 2 completed." >> /home/shared/$USER-cycles.txt

   sleep 60
   echo "cycle 3 completed..."
   echo "cycle 3 completed." >> /home/shared/$USER-cycles.txt

   echo "All cycles complete. Job finished!"

Run ``bash cycles.sh`` locally and it works — but then you're committed to two and a half minutes of sitting there, and a real cluster wouldn't let you hog the machine that way anyway. Feel free to interrupt it with **Ctrl+C** once you've seen the first cycle land. We're about to hand the whole thing to *SLURM* instead.

Turning it into a batch job
---------------------------

The script is finished as a *program*. To make it a *job*, we add the header lines that speak to the scheduler. These go right after the shebang, before any commands:

.. code-block:: bash

   #!/bin/bash
   #SBATCH --job-name=cycles
   #SBATCH --output=cycles-%j.out
   #SBATCH --error=cycles-%j.err
   #SBATCH --time=00:05:00
   #SBATCH --cpus-per-task=1
   #SBATCH --mem=512M

They look like comments, and to ``bash`` that's exactly what they are — it skips any line starting with ``#``. *SLURM*, though, reads them before the job starts and treats them as the job's shopping list:

* ``--job-name`` is the label that will appear in ``squeue``.
* ``--output`` and ``--error`` are **where the two kinds of traffic are kept**. Anything your script ``echo``\ s normally (standard output) goes into ``cycles-%j.out``; anything that goes wrong (standard error) lands separately in ``cycles-%j.err``. The ``%j`` is a placeholder *SLURM* replaces with the job's ID, so each submission gets fresh files instead of overwriting the last run's.
* ``--time`` is the ceiling: this job may have five minutes of the cluster's time, no more. It's an honest estimate of the two and a half minutes of ``sleep``\ s we programmed, with a little slack.
* ``--cpus-per-task`` and ``--mem`` say what the job needs to run at all: one CPU core and 512 megabytes of memory. Modest, like our job itself.

.. warning::

   Two rules for ``#SBATCH`` lines: they must all appear **before the first real command** in the script, and there must be **no spaces** around the ``=``. Break either rule and *SLURM* will silently ignore the line — you'll find out when your job runs with the wrong settings, or not at all.

.. note::

   Notice that ``--output`` and ``--error`` are *relative* paths — no leading slash, no ``~``. *SLURM* resolves them against the directory you submit from, so as long as you run ``sbatch`` from your ``scripts`` directory (we'll do exactly that), both files land there. This is also why you won't see ``~`` in the header: paths like these are safest left plain and predictable.

.. hint::

   Where do the output files physically appear? ``ls ~/scripts/cycles-*.out`` after a run will show them: ``cycles-<number>.out`` and ``cycles-<number>.err``, named after the job. The ``.err`` file for a healthy job will be **zero bytes** — empty is exactly what you want to see there.

Submit, watch, collect
----------------------

Everything's in place. Submit the job from your ``scripts`` directory:

.. code-block:: bash

   cd ~/scripts
   sbatch cycles.sh

.. code-block:: text

   Submitted batch job <number>

Jot down your real job ID. Now the waiting game begins, and this time there's genuinely something to watch. Check on it:

.. code-block:: bash

   squeue -u teamone

.. code-block:: text

               JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
              <number>     debug    cycles  teamone  R       0:41      1 fakehpc

There's your script, ``R`` for running, with the ``TIME`` column ticking upward — one line, sixty seconds, two minutes... While it runs, peek at the output file *mid-flight*:

.. code-block:: bash

   cat cycles-<number>.out

.. code-block:: text

   This is your home directory: /home/teamone
   This is the current working directory: /home/teamone/scripts
   The output and error files for this job are written to /home/teamone/scripts.
   This is the shared directory: /home/shared
   A file named teamone-cycles.txt was created here by your job.
   Waiting 30 seconds before the first cycle...
   cycle 1 completed...
   cycle 2 completed...

The file is **growing while you watch** — each ``echo`` lands in it the moment the script reaches that line. This is one of the great quiet joys of cluster work: you can check on a job's progress from anywhere, at any time, without disturbing it. For a truly live view, swap ``cat`` for:

.. code-block:: bash

   tail cycles-<number>.out

which streams new lines as they arrive until you press **Ctrl+C** to stop watching (stopping ``tail`` does *not* stop the job — the job doesn't know you're watching at all).

Meanwhile, the shared file is filling up for your teammates to see:

.. code-block:: bash

   cat /home/shared/$USER-cycles.txt

Give it a minute or two, run ``squeue`` again, and eventually the queue will come back empty — your job has finished. The proof is in the last line of the output file:

.. code-block:: bash

   cat cycles-<number>.out | tail -1

.. code-block:: text

   All cycles complete. Job finished!

That's the full loop the last chapter sketched, now with a script of your own inside it: **write, submit, watch, collect.** The ``.err`` file, for the record, should still be sitting there at zero bytes — no news is good news.

.. note::

   If you're curious what went into a job after it leaves the queue, ``squeue`` will no longer know about it — small jobs vanish quickly, as we warned. The files it left behind (``cycles-*.out``, ``cycles-*.err``, and the shared ``$USER-cycles.txt``) are the durable record. On a real cluster with accounting enabled, ``sacct`` would keep a full history; our teaching cluster keeps the simpler story: read what the job wrote.

Where we're headed
------------------

Take stock of the whole arc. You started this course by building a virtual machine, learned to find your way around a file system from the command line, tunneled into the virtual machine with nothing but a username and a password, handed work to a scheduler you can't see, and wrote a program that runs unattended, reports where it's writing, and coordinates with a shared directory your whole team can read.

That's not a collection of party tricks; it's the working vocabulary of high performance computing. On a real university cluster the commands are identical: ``sinfo``, ``srun``, ``sbatch``, ``squeue``, ``scancel``, scripts with ``#SBATCH`` headers, output landing in your ``scripts`` directory, data in shared space. The machine is bigger and the system administrators are stricter, but nothing you've learned here changes.

Where you might go next is a matter of taste: scripts that accept **arguments** so one file serves many purposes; **loops and conditions** so bash does the thinking for you; **environment modules** to load compilers and libraries on real clusters; or longer jobs that crunch overnight while you sleep. Any of those is a fine thread to pull. For now, though — take a moment to appreciate that an hour ago you were typing commands one at a time, and today a program you wrote is running on a cluster on its own.

That's the leap. Well navigated.