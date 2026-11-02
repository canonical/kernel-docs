.. meta::
   :description: Ubuntu Kernel build initial setup. Preparing to build the kernel.
.. owners:: bjdean
.. tags:: reference

Building the Ubuntu kernel: initial setup
=========================================

Ubuntu packages (and thus kernels) are always built in a chroot matching their
series: e.g., a Stonking package will be built a Stonking chroot, a Resolute
kernel will be built in a Resolute chroot, etcetc.

A detailed explanation of what a chroot is and how it works is beyond the scope
of this document, please refer to the following `chroot`_ page for more information.

At the time of this writing, the :doc:`UKN <uknext>` tracks the Ubuntu Stonking series, thus the
example below will build a Stonking chroot: substitute Stonking with the active Ubuntu
devel series at the time of reading this doc.

Once set up, you can reuse your chroot to build as many kernels as you want,
this section is a one shot process (and can be skipped if you already have the
target chroot).


To setup the chroot, we will be using some helper scripts written by the Ubuntu kernel team:

1. if your user is not part of the ``sbuild group``, add it:

.. code-block:: shell

       $ sudo usermod -a -G sbuild $USER
       # logout and login to let group change take effect

2. download the kteam-tools:

.. code-block:: shell

       $ git clone git://kernel.ubuntu.com/ubuntu/kteam-tools.git

3. build the Stonking chroot:

.. code-block:: shell

       $ sudo mkdir -p /usr3/chroots
       $ sudo kteam-tools/chroot-setup/make_chroot stonking amd64 http://archive.ubuntu.com/ubuntu

4. done, your chroot is ready:

.. code-block:: shell

       $ schroot -l
       chroot:stonking-amd64

To enter the chroot:

.. code-block:: shell

       $ schroot -c stonking-amd64
       (stonking-amd64)$

To exit the chroot:

.. code-block:: shell

       (stonking-amd64)$ exit
       logout
       $

.. _chroot: https://help.ubuntu.com/community/BasicChroot
