================
Launch Multipass
================

We're going to launch a *Multipass* instance using a pre-made template. This will ensure everybody has the same environment to work with. Also, your team profile and login information should be set up automatically.

Find and download the template from the companion `course repository <https://github.com/JTMelly/NavigatingCourse/blob/main/VMsetup/fake-hpc-init.yaml/fake-hpc-init.yaml>`_. The file is called ``fake-hpc-init.yaml`` and it is located in a directory called ``VMsetup``. Click the "Download raw file" icon in the top right corner of the screen. Navigate to the location of the downloaded file on your computer and open a terminal window or command prompt at that location.

.. hint::

   If you need instructions on how to open a terminal window or command prompt either do a quick search online (e.g., "open terminal window on Mac" or "open command prompt on Windows") or read ahead in the "Terminal emulators" section.

Run the following command at the prompt:

.. code-block:: bash

   multipass launch 24.04 --name fakehpc --cpus 4 --memory 4G --disk 10G --cloud-init fake-hpc-init.yaml

.. note::

   You may change the number of CPUs, memory, and disk size based on your system's capabilities.

Again, run the following at the prompt and make a note of your IP address:

.. code-block:: bash

   multipass info

.. warning::

   It's generally a good idea to understand what commands do before running them on your PC. We've done our best to create a basic, functioning environment for you to use and we'll do our best to clean everything up at the end of the course. Initializing *Multipass* from the YAML file will run scripts that create user profiles, install packages, and initialize services within the virtual environment. One quick way to learn more about what's in the YAML template or what the above commands do is to ask an AI tool to read and explain them to you.