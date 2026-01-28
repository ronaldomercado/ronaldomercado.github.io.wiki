Debian system update
====================

Commands to update::

  sudo apt update
  sudo apt upgrade

Following the steps from the `'setup workstation' pages <https://epics-containers.github.io/main/tutorials/setup_workstation.html>`_

Install 'code' from microsoft::

   sudo dpkg -i code_1.108.2-1769004815_amd64.deb

The download link is `Download visual studio code <https://code.visualstudio.com/download>`_

EPICS extensions
=================

https://github.com/epics-extensions/tree-sitter-epics

workstation detail
==================
::

    tempuser@tempuser-Precision-Tower-3430:/etc$ lsb_release -a
    No LSB modules are available.
    Distributor ID:	Ubuntu
    Description:	Ubuntu 24.04.3 LTS
    Release:	24.04
    Codename:	noble


Docker vs podman
================

Docker requires admin access, then it's better to use podman. Removing docker is::

   sudo apt autoremove docker-compose-v2

![test image](https://github.com/ronaldomercado/ronaldomercado.github.io/blob/master/image-2026-1-28_14-18-29.png)

