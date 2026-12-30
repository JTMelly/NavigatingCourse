================
Rice your Prompt
================

If you've been staring at boring, monotone font this whole time, let's make your prompt look fancy. While this may seem like it's just for fun, changing your prompt appearance can help you 1) quickly interpret information on your screen through colors and icons and 2) reinforce notions of configuration and dotfiles.

Let's try *Starship* because it's fairly easy for beginners, should work across most platforms, distributes presets that we can use out of the box, and because they've already written excellent instructions that we can avoid repeating here (our typing fingers are lazy).

.. hint::

   Do your best to follow the instructions at `starship.rs <https://starship.rs/>`_. The steps below provide a general outline of the process, but the *Starship* contributors have already written excellent documentation, much better than we could do.

General Outline
------------------

* Choose and install a **mono** `nerdfont <https://www.nerdfonts.com/>`_ (needed to render icons, mono works best for evenly-spaced characters).
* Install the *Starship* binary.
* Edit your shell's config file (just like we did to make an alias) to initialize *Starship* on launch (the official instructions have you use ``eval`` to add the line to the config file directly without making the edit in a text editor).
* Jump straight to the *Starship* presets and follow their instructions to create a ``~/.config/starship.toml`` for the preset you like.

.. hint::

   Each of the steps above may seem obtuse at first glance, but we've covered most of them and, for the most part, it's just a matter of putting dotfiles in their correct locations and making sure they contain the text we want. (Installing a *nerdfont* is new, but should only take a second if you do a quick online search for how to install a font on your system.)

.. note::

   We only proposed *Starship* because it's fairly straightforward and well-documented. Alternatives such as *Oh My Zsh* and *powerlevel10k* exist. Consider exploring these. They may even have guided configuration utilities...

