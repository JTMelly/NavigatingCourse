=======================
Running Jobs with SLURM
=======================

So far, every command you've typed has run the moment you pressed **Enter** — first on your own laptop, then on the remote machine you logged into over *SSH*. That works beautifully while you're the only one using the machine. But a real cluster is shared by many people, and if everyone's heavy work ran the instant it was typed, the machine would never keep up.

So clusters strike a bargain with their users: you don't run heavy work yourself, you *hand it over*. A program called the **scheduler** takes your work, waits in line until resources are available, runs the job, and keeps the results safe until you come back for them. On our cluster the scheduler is *SLURM*, which stands for "Simple Linux Utility for Resource Management." It is one of the most common schedulers you'll meet in the wild.

The deal is simple: you describe what your job needs, *SLURM* finds it a home, and you come back for the results, even after hours have passed and you've logged off entirely.

What you'll need
----------------

* An *SSH* session open on the cluster, logged in as your team user (``teamone``, ``teamtwo``, and so on).
* A small batch script to submit. If you don't have one yet, make yourself a ``scripts`` directory and get a copy of the sample script from the ``shared`` directory in ``/home``.

.. code-block:: bash

   cd ~
   mkdir -p scripts
   cp /home/shared/hello.sh ~/scripts/


Remember that everything from here on happens **on the remote machine**. The commands, the scripts, and the files they produce all live there. Your laptop is just watching through the tunnel.

.. hint::

   Lost your session? Open a terminal on your own machine and reconnect the way you did in the last chapter: ``ssh teamone@xxx.xxx.xx.x``, replacing the address with the one from ``multipass info``.

Looking around with sinfo
--------------------------

The first question on any new cluster is "what am I working with?" *SLURM* answers with ``sinfo`` — short for "scheduler info":

.. code-block:: bash

   sinfo

You'll get back something like this:

.. code-block:: text

   PARTITION  AVAIL  TIMELIMIT  NODES  STATE  NODELIST
   debug*        up  infinite       1   idle  fakehpc

Read it line by line:

* There is one **partition** — think of it as a queue, a slice of the cluster with its own rules about who may use it and for how long. Ours is called ``debug``, and the asterisk marks it as the **default**, so jobs land there unless you say otherwise.
* It is ``up`` (available) with an ``infinite`` time limit.
* It contains one node, and that node is ``idle`` — no jobs running, ready for work. Its name, ``fakehpc``, is just your virtual machine's name; if you renamed your instance, you'll see that instead.

.. note::

   On a university cluster this table could be much longer, with partitions like ``compute``, ``gpu``, and ``long`` — the last one for jobs that need days rather than minutes. The habit we're building is the one that scales: run ``sinfo`` first, find a partition that's up, and see what's free.

.. hint::

   ``sinfo -N`` breaks the same information down one node per line, which becomes useful once a cluster has hundreds of them. For our single-node setup it just shows the same node again.

Running a quick command with srun
---------------------------------

The fastest way to watch the scheduler earn its keep is ``srun`` — "scheduler run." It asks *SLURM* for a slice of the cluster, runs one command on it, and shows you the answer:

.. code-block:: bash

   srun hostname

Back comes the node's name:

.. code-block:: text

   fakehpc

Compare that with the last chapter, when you typed ``hostname`` over *SSH* and the machine answered directly. This time your command went *through* *SLURM*: it was matched with resources, launched on the node, and the result came back out the other side. For a single command that feels like an excessive round trip, but it's the exact same machinery we'll use for jobs that run for hours.

.. warning::

   Your command, ``srun``, may wait in the queue if the requested node is already busy. It's also possible your institution may not allow ``srun`` directly, in which case we'll have to submit a batch job, up next.

Submitting a batch job
----------------------

One-off commands are fine for quick checks, but real work doesn't fit in a single line. What we want is a **batch job**: a small program that waits its turn in the queue and then runs unattended, writing its results to a file you can collect later.

Batch jobs live in shell scripts. At the top of the script sit a few special header lines — written in the ``#SBATCH`` style (we'll dive into full scripts in the next chapter) that tell *SLURM* what the job needs: a name, a place for its output, and honest estimates of the time, memory, and CPU cores it will use. Below that header sits an ordinary ``bash`` script, with the same types of commands you met back in the "shell" chapter. We'll write one from scratch in the next chapter; for now, use the ready-made script provided.

Sending it to the scheduler
+++++++++++++++++++++++++++

Submitting the job takes one command:

.. code-block:: bash

   cd ~/scripts
   sbatch hello.sh

If all goes well, *SLURM* answers immediately:

.. code-block:: text

   Submitted batch job 12345

That number — fictional here, but real on your machine — is your job's identity for the rest of its life. Every command that deals with this job will ask for it, so it's worth jotting down.

.. note::

   In the above example we first changed the working directory, then submitted the job from where the script lives. It's also possible to submit a job from anywhere by providing the full path to the script (e.g., ``sbatch /home/teamone/scripts/hello.sh``.)

Watching your job
+++++++++++++++++

Now the job belongs to *SLURM*, and you can check on it with ``squeue``, the scheduler's queue:

.. code-block:: bash

   squeue

.. code-block:: text

               JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
              12345     debug     hello  teamone  R       0:03      1 fakehpc

The columns tell the story: the job ID ``sbatch`` handed you, the partition it landed in, its name, its owner, and — the one you'll stare at most — its **state**. ``R`` means it is running; had the cluster been busy, you'd instead see ``PD`` for *pending*, with a reason in parentheses at the end of the line, such as ``(Priority)`` for "other jobs are ahead of you" or ``(Resources)`` for "waiting for a free node." The ``TIME`` column counts how long the job has been running.

``squeue`` shows everyone's jobs — on a shared cluster that can be a long list — so it pays to filter to your own:

.. code-block:: bash

   squeue -u teamone

.. note::

   If ``squeue`` comes back empty, don't panic: on a cluster this small, jobs often finish faster than you can type the command to check on them. An empty queue means *nothing is waiting*, not that something went wrong. The proof of success is the output file, which brings us to...

Collecting the results
++++++++++++++++++++++

.. code-block:: bash

   ls
   cat hello-12345.txt

.. code-block:: text

   hello-12345.txt
   hello.sh
   Hello from fakehpc
   This job ran on 2 CPU(s).

There it is: your script ran on the node while you did nothing at all. The output file sits in whichever directory you submitted from, named after the job ID (unless the script's header pointed somewhere else). This is the whole loop of cluster work in miniature: **write, submit, wait, collect.** You can log off between any of those steps; *SLURM* will happily keep running without you.

Cancelling a job
----------------

Sometimes you spot a typo in the script thirty seconds after submitting it. Don't wait for the job to finish. Take it back with ``scancel``, followed by the job ID:

.. code-block:: bash

   scancel 12345
   squeue -u teamone

The second command confirms it: your job is gone from the queue. Cancelling is completely normal — everyone does it, constantly, and it costs nothing.

To practice without waiting on your real work, ``sbatch`` has a handy ``--wrap`` flag that builds a throwaway script around any one-liner you give it:

.. code-block:: bash

   sbatch --wrap="sleep 300"
   squeue -u teamone

Note the new job ID it prints, watch it appear in ``squeue`` with ``R`` next to it, then ``scancel`` that ID to send it on its way.

.. hint::

   ``--wrap`` is perfect for quick experiments: "how long does this command really take?", "what does the output look like?" This trick avoids littering your home directory with one-off scripts.

Where you're working
--------------------

Here's one habit worth forming now, before it really matters. On a real cluster, the machine you connect to over *SSH* is called the **login node**, and it is shared by everyone for exactly three jobs: editing files, looking around, and submitting work. Running heavy computation there is cluster etiquette violation number one — it slows down every other person's session. The heavy work belongs on the **compute nodes**, reached only through the scheduler.

Our virtual machine wears both hats — the login node and the compute node are the same box — so you can't really put a foot wrong here. But learn the distinction anyway: poke around interactively with quick ``srun`` commands, and hand anything long or heavy to ``sbatch``. On a real cluster, that reflex will save you a very awkward email from the system administrator.

Where we're headed
------------------

Take stock of what you can do now. You can survey a cluster with ``sinfo``, fire off a quick command with ``srun``, hand a script to the scheduler with ``sbatch``, watch it in ``squeue``, collect the output it wrote, and cancel it with ``scancel``. That is the daily vocabulary of anyone who works with a shared machine. And you learned it in an afternoon!

We've been treating ``hello.sh`` as a black box — something that simply exists, with mysterious ``#SBATCH`` lines at the top. Next, we'll open it up: learn what each of those header lines means, build a script of our own around a real command, and hand the whole thing over to *SLURM* to run while we go get a coffee.
