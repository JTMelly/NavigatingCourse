==================================
"Navigating" Course Documentation
==================================

.. image:: https://img.shields.io/badge/status-active-brightgreen.svg
   :alt: Project Status

**Navigating the Command Line: Take the Leap from Personal Computers to High Performance Clusters**

These materials were designed to accompany the "doing science" short course, `SC2.12 <https://meetingorganizer.copernicus.org/EGU27/session/62722>`_, offered during the European Geosciences Union General Assembly, 2027 (`EGU 2027 <https://www.egu27.eu/>`_). Those wishing to participate in the course are urged to **follow the "Getting Set Up" steps before the start of the course**. This will increase the chance we'll get through all topics in the short time we're together. If you don't want to install the suggested software (or didn't bring a laptop), form a team with someone who has it installed!

Essentially, we'll create a virtual machine on your personal computer that will be used to simulate a high performance university cluster or similar environment. Then we'll practice connecting to the cluster and convincing it to do work for us. Afterward, we can clean up and remove any installed software and/or files from your PC.

Course repo
-----------

The course repository lives on `Codeberg <https://codeberg.org/jtmel/NavigatingCourse/src/branch/main>`_. No need to worry about this detail for now but feel free to explore. Later, we'll download a YAML file from the repo that will serve as a template to build your virtual machine. Be aware that Codeberg has introduced some technology to weed out bots and AI, so pages may take a moment to load. Be patient and you should be able to access the needed files.

.. toctree::
   :maxdepth: 2
   :caption: Getting Set Up

   01setup/installmultipass
   01setup/launchmultipass

.. toctree::
   :maxdepth: 2
   :caption: Basic Shell Commands

   02shell/terminalemulator
   02shell/commands

.. toctree::
   :maxdepth: 2
   :caption: Remote Connection

   03remoteconnection/remote

.. toctree::
   :maxdepth: 2
   :caption: Job Scheduler

   04scheduler/slurm
   04scheduler/bash

.. toctree::
   :maxdepth: 2
   :caption: Cleanup

   05cleanup/cleanup

..
   .. toctree::
      :maxdepth: 2
      :caption: Extra Credit

      05extracredit/alias
      05extracredit/realmodel
      05extracredit/distros
      05extracredit/rice
