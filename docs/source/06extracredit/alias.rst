===============
Create an Alias
===============

Let's create a shortcut to avoid typing ``user@xxx.xxx.xx.x`` every time we want to connect to our remote computer. We'll substitute our username and IP address with some phrase that's shorter and easier to remember; ``accesscluster``, for example. To accomplish this we need to locate some *dotfiles*, so called because they start with a dot, "." to keep them hidden most of the time. If you have *zsh* we'll look for **.zshrc** and if you have *bash* we'll look for **.bashrc**.

.. hint::

   Not sure which shell you're in? ``echo $0`` will tell you — we covered that in *Basic Shell Commands*. And a quick ``ls -a ~`` lists the hidden dotfiles in your home directory, the ones we're about to edit.

zsh
------------------

* Look for **.zshrc**. It's usually at ``~/.zshrc`` but may not exist by default.
* Create ``~/.zshrc`` if it doesn't exist.
* Create ``~/.zshrc-aliases`` too.
* Use an editor like *nano* to point ``~/.zshrc`` toward your aliases; add the following to the file, then save and exit:

.. code-block:: bash

   if [ -f ~/.zshrc-aliases ]; then
     . ~/.zshrc-aliases
   fi

* Again, with *nano*, add the alias to ``~/.zshrc-aliases``, save, and exit:

.. code-block:: bash

   alias accesscluster='ssh user@xxx.xxx.xx.x'

* Back in the terminal, use the following to reload your configuration, then try out the alias:

.. code-block:: bash

   source ~/.zshrc
   accesscluster

You should get asked for your credentials to log in!

.. note::

   ``source ~/.zshrc`` just reloads your configuration, so you only need to use it after you've edited your config files. Instead of typing this you could also just close then reopen your terminal and the config gets loaded at startup.

bash
------------------

The process for *bash* is nearly identical — only the file names change.

* Look for **.bashrc**. It's usually at ``~/.bashrc``; on Linux it's almost always there already, but it may not be.
* Create ``~/.bashrc`` if it doesn't exist.
* Create ``~/.bashrc-aliases`` too.
* Use an editor like *nano* to point ``~/.bashrc`` toward your aliases; add the following to the file, then save and exit:

.. code-block:: bash

   if [ -f ~/.bashrc-aliases ]; then
     . ~/.bashrc-aliases
   fi

* Again, with *nano*, add the alias to ``~/.bashrc-aliases``, save, and exit:

.. code-block:: bash

   alias accesscluster='ssh user@xxx.xxx.xx.x'

* Back in the terminal, use the following to reload your configuration, then try out the alias:

.. code-block:: bash

   source ~/.bashrc
   accesscluster

You should get asked for your credentials to log in!

.. note::

   *macOS* users running *bash*: *Terminal* opens a *login* shell, which reads ``~/.bash_profile`` instead of ``~/.bashrc``. If the alias isn't picked up, create ``~/.bash_profile`` containing the same ``if`` block and open a new terminal window. (Newer Macs start in *zsh* by default, in which case everything above already worked as written.)

.. warning::

   *Windows* users in ``PowerShell``: aliases live somewhere else entirely — the file named by ``$PROFILE`` — and use different syntax, so this page covers *bash* and *zsh* only.

Other shells
------------------

Don't panic if ``echo $0`` told you that you're running something else — *fish*, perhaps. The idea is the same in every shell: each one reads a startup file when it opens, and you point that file at a collection of aliases. Only the names and locations change — *fish*, for example, keeps its configuration in ``~/.config/fish/config.fish``. The alias line itself, ``alias accesscluster='ssh user@xxx.xxx.xx.x'``, is the same in *zsh* and *bash*; for anything else, a quick search for "add an alias" plus your shell's name will turn up the right file.

.. warning::

   At this point we're making some modifications that are not covered under "Cleaning Up," above. Proceed as you see fit and know that you have the skills to undo any changes you make. Where needed, use resources such as a quick web search to see what others have done in your situation.