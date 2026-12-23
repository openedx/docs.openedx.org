.. _qs Dev First PR:

Quick Start: First Open edX Pull Request
########################################

.. tags:: developer, quickstart

.. contents:: Steps to Making your First Pull Request
   :local:
   :class: no-bullets

Welcome to the Quickstart guide for new Open edX contributors. 

This tutorial is focused on teaching you how to make a noticeable
change to the platform equivalent to a "hello world" exercise.

By the end of this tutorial, you will have completed all the steps
necessary to begin contributing to the Open edX project.

These include:

* Setting up your development environment;
* Making your first commit;
* Submitting your first pull request (PR);
* :ref:`Signing your Contributor License Agreement (CLA) <Signing CLA>`
* Reviewing the `Open edX AI Policy <https://github.com/openedx/.github/blob/master/AI_POLICY.md>`_

We assume you are comfortable with the command line, and understand the basics
of using Git, GitHub, Docker, and python basics.

This Quickstart is written for first-time contributors to the Open edX project.
If you are setting up a development environment, see the :ref:`Tutor QS (Dev)`
Quickstart; if you are working on a frontend, see the :ref:`Tutor for MFE QS`
Quickstart.

.. contents::
 :local:
 :depth: 1

Before you start
****************

.. admonition:: System Requirements

   For the smoothest experience, we recommend that your computer has at least
   **16 GB of RAM, 2 CPUs, and at least 50 GB of Free disk space**.

This tutorial is written for users of macOS or Linux.
It has been tested with both common 64-bit processor families:
x86-64 (a.k.a. Intel-64) and ARM-64 (used in newer Apple laptops, including M1, M2, etc.).
Additionally,
you will need to have the following installed or configured, and know at least
the basics of using them, before proceeding:

* Git (see `GitHub's set up Git guide
  <https://help.github.com/en/github/getting-started-with-github/set-up-git>`_)

* A `GitHub account <https://github.com/signup>`_

  * Additionally, we strongly recommend setting up 2-factor authentication.

* `Python 3.11 <https://www.python.org/downloads/>`_

* Your favorite code editor (our team uses
  `VSCode <https://code.visualstudio.com/download>`_,
  `Emacs for Mac OS X <https://emacsformacosx.com/>`_,
  `NeoVim <https://neovim.io/>`_,
  `MacVim <https://github.com/macvim-dev/macvim>`_,
  and others)

.. _homebrew: https://brew.sh

Install Docker
**************

Install `Docker Desktop <https://docs.docker.com/desktop/>`_ and launch
it. You can check that it is running correctly with::

    docker run --rm hello-world

You should see a message that starts with the following::

   Hello from Docker!
   This message shows that your installation appears to be working correctly.

On macOS, by default, Docker allocates at most 2 GB of RAM to containers; the
Open edX software requires at least 8 GB. macOS users should follow these instructions
from the `official Docker documentation
<https://docs.docker.com/docker-for-mac/#advanced>`_ to allocate at least 8 GB
to the Docker daemon.


Installing Tutor Main
************************

Tutor main is the best solution for using Tutor as your development
environment and tracking the bleeding edge of the Open edX platform
code.

Follow the official instructions for installing Tutor Main.

.. admonition:: Use Virtual Environments

   The Tutor documents will recommend this as well, but please do
   yourself the favor of using python virtual enviroments.  Doing so
   will make managing multiple repositories and dependency versions
   much easier.

`Official Tutor tutorial <https://docs.tutor.edly.io/tutorials/main.html#running-open-edx-on-the-master-branch-tutor-main>`_


Working with a fork
*******************

At this point you should have a Tutor installation that is suitable for
development, but you're still missing a practical way to edit the code, test
it locally, and then contribute it back.

The Open edX backend code lives in the ``openedx-platform`` repository. This
tutorial's exercise changes a frontend, but most contributions need the backend
too, so let's start by creating your own personal "fork" of it. A "fork" is
essentially your own copy of the repository. `See here <https://docs.github.com/en/get-started/quickstart/fork-a-repo>`_ to learn more about forks.

Forking edx-platform
====================

Assuming you're logged in to GitHub, forking a repository is easy.  Visit the
``openedx-platform`` repository at this URL:

https://github.com/openedx/edx-platform

Now, click the :guilabel:`Fork` button on the top right, and in the next
screen, select your personal account as the owner.  After you click the
:guilabel:`Create fork` button, you'll be taken to your own version of the
``openedx-platform`` repository.

Cloning your fork
=================

Your ``openedx-platform`` currently only exists on the GitHub servers.  You'll now
create a local copy of it (a "clone").

First, fetch the git URL of your fork.  Navigate to its web page (to which you
were taken after creation), click on the :guilabel:`Code` button, select
the **HTTPS** tab, and copy the URL given.  It should look like this::

   https://github.com:<your_github_username>/edx-platform.git

Now, from the same top level directory you created above, clone the repository
as follows:

.. code-block:: bash

   cd ~/openedx
   git clone  https://github.com:<your_github_username>/edx-platform.git

You'll now have an ``openedx-platform`` directory containing a local clone of your
fork.  It is not yet wired into your Tutor development environment, though.
This is what you'll do next.

Mounting edx-platform
=====================

To have Tutor run your local fork of edx-platform, you have to tell it to do so
on start up.  It is a simple CLI parameter that points Tutor to the directory where
the code lives.

To set up your local enviroment to update edx-platform, follow the
`official instructions
<https://docs.tutor.edly.io/tutorials/edx-platform.html>`_

From this point on, whatever changes you make to the code in your clone should
be visible in your local LMS instance immediately.

Working with an MFE
===================

Most of the Open edX platform's frontends have migrated from backend
Django templates to frontend apps based on the React framework, also
called microfrontends (MFEs). If you are interested in updating frontend
code, this is probably where you want to focus. Tutor serves these apps
through its ``mfe`` plugin.

Start by verifying that the ``mfe`` plugin is installed and enabled:

.. code-block:: bash

   (tutor-main) $ tutor plugins list

   NAME         STATUS          VERSION
   ...
   mfe          ✅ enabled      22.1.2

If ``mfe`` isn't enabled, run the following commands to enable it:

.. code-block:: bash

   (tutor-main) $ tutor plugins enable mfe
   (tutor-main) $ tutor dev launch

On Tutor main, the learner dashboard and several other core frontend
apps are built with `frontend-base <https://github.com/openedx/frontend-base>`_
and served together as a single site. Log in to your LMS, then verify
that the learner dashboard works at
``http://apps.local.openedx.io:8080/learner-dashboard/``. If you don't have
a user yet, create one with:

.. code-block:: bash

   (tutor-main) $ tutor dev do createuser --staff --superuser <username> <email>

To change the learner dashboard, follow the same fork and clone workflow
described above for the
``https://github.com/openedx/frontend-app-learner-dashboard``
repository. Keep the name of the cloned directory as
``frontend-app-learner-dashboard``: Tutor relies on it to recognize the app.

Then add a Tutor mount for your cloned directory, and relaunch Tutor:

.. code-block:: bash

   (tutor-main) $ tutor mounts add /path/to/frontend-app-learner-dashboard
   (tutor-main) $ tutor dev launch

Tutor now builds and starts an ``mfe-dev`` service: a development server
that runs the site with your clone mounted in it, and rebuilds it whenever
you change a file. The first start takes a few minutes while it installs
the site's packages. You can follow its progress with:

.. code-block:: bash

   (tutor-main) $ tutor dev logs -f mfe-dev

Once the logs say ``compiled successfully``, the learner dashboard at
``http://apps.local.openedx.io:8080/learner-dashboard/`` is served from your
clone.

.. image:: /_images/developers_quickstarts/learner_dashboard_before.png
   :alt: Learner Dashboard page without any of our changes.

.. seealso::

   The `tutor-mfe documentation <https://github.com/overhangio/tutor-mfe>`_
   explains how to develop frontend apps and MFEs with Tutor in more detail.

Exercise: Update the Learner Dashboard
**************************************

The Learner Dashboard is the first page that students will see after they log
into Open edX. Your development server provides it at
``http://apps.local.openedx.io:8080/learner-dashboard/``.

As an exercise, you're going to make a small edit to the top of this page. This
is not a change that will be merged upstream, but it will demonstrate the
steps you will have to go through to make a real change.

.. note::

   This exercise is deliberately simple. We don't recommend forking an MFE to
   customize it: for simple changes, design tokens and frontend plugin slots are
   a much better alternative.

Edit the Component
==================

The page is built by the React component in
``src/containers/Dashboard/index.jsx``. We're going to add a simple welcome
message above the list of courses, as the first child of the
``DashboardLayout`` element:

.. code-block:: jsx

   <DashboardLayout
     ...
   >
     {/* start new content */}
     <p>Welcome to your dashboard!</p>
     {/* end new content */}
     <PathwaysPanelSlot pathwaysByCategory={pathways} />
     <CoursesPanel />
   </DashboardLayout>

Feel free to replace the welcome text with any message you'd like and save the
file. The development server rebuilds the page when the file changes. When you
reload it in your browser, you should see something like this:

.. image:: /_images/developers_quickstarts/learner_dashboard_after.png
   :alt: Learner Dashboard page after we add the welcome message.

Standard Operating Procedure For Backend or Frontend Changes
============================================================

Make a Commit
-------------

Now that you've saved your changes, you can make a commit. From your
``frontend-app-learner-dashboard`` directory, first make a new branch with the
name ``developer_quickstart``::

    git checkout -b developer_quickstart

Then we can create the actual commit. Note that Open edX commit messages should
follow :doc:`openedx-proposals:best-practices/oep-0051-bp-conventional-commits`
practices. In our case, we're making a new feature, so our commit message must
be prefixed with "feat:" like so::

    git commit -a -m "feat: add welcome message to learner dashboard"

Push the Commit to Your Fork
----------------------------

Now push your changes to a new branch in your fork::

    git push --set-upstream origin developer_quickstart

If you get a ``fatal: Authentication failed`` error, authenticate Git Hub by running::

   gh auth login

`Learn more about authentication <https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github#about-authentication-to-github>`_.


Create A Pull Request
---------------------

Go to your fork.

``https://github.com/<your_github_username>/frontend-app-learner-dashboard``

At the top of the page you'll see a section that will suggest that you make a
new pull request.  Go ahead and click the big green button.

.. image:: /_images/developers_quickstarts/new_pull_request_suggestion.png
   :alt: Screenshot of the Review and Create Pull Request button.

This will bring up a form which you don't need to make any changes in for now.
Go ahead hit "Create Pull Request" again.

.. image:: /_images/developers_quickstarts/pull_request_form.png
   :alt: Screenshot of the Pull Request Form with "Create Pull Request" highlighted.

Congratulations, you have made a new pull request for a change against the
Open edX project!

.. image:: /_images/animated_confetti.gif
   :alt: Animated confetti.
   :target: https://commons.wikimedia.org/wiki/File:Wikipedia20_animated_Confetti.gif


Because this was a practice PR, it will be closed without the changes being
accepted.  This is so others can continue to go through the same quickstart.

However for any real changes you make in the future, you can expect that the
reviewers will review your changes and may ask for changes or accept your
changes as is and merge them.

.. note::
   .. include:: /documentors/how-tos/reusable_content/sign_agreement.txt

If you are now looking for something to work on, please see :ref:`qs Dev Contributing`.

If you need more help or run into issues, check out the :ref:`Getting Help with Open edX`
section of the documentation for links to some places where you could get help.

.. seealso::

   :ref:`qs Dev Contributing` (Quickstart)

   :ref:`Open edX Developer's Guide` (Reference)

   `Intro to the Open edX Project & Contributing <https://apps.training.openedx.io/catalog/courses/course-v1:OpenedX+OEX101+2023/about>`_ (Training Course)

   `Open edX Developer Onboarding <https://apps.training.openedx.io/catalog/courses/course-v1:OpenedX+OEX-Dev101+2024/about>`_ (Training Course)

**Maintenance Chart**

+--------------+-------------------------------+-----------------------------------+--------------------------------+
| Review Date  | Working Group Reviewer        |   Release                         |Test situation                  |
+--------------+-------------------------------+-----------------------------------+--------------------------------+
| 2025-03-19   | e0d (Ed Zarecor)              | master/main, on Tutor dev locally | Pass                           |
+--------------+-------------------------------+-----------------------------------+--------------------------------+
| 2026-12-23   | irfanuddinahmad (Irfan Ahmad) | master/main, on Tutor dev locally | Pass (see PR #1567)            |
+--------------+-------------------------------+-----------------------------------+--------------------------------+
