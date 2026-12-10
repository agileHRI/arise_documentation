.. _arise_ready:

Make your Module ARISE-ready
============================

A module is *ARISE-ready* when another team can understand it, run it and reuse it without asking you.
This checklist summarises what the ARISE mentors look for when an open-call experiment releases its reusable module.

1. Describe it
--------------

- The industrial problem, and the **mission, task and skill** it serves (see the Agile HRI Starter Kit in :ref:`agile_hri`).
- Inputs and outputs (the *skill contract*): topics, services, actions and message types.
- Supported robots and platforms, and known limits.

2. Make it run
--------------

- ROS 2 (Vulcanexus or ROS 2 Jazzy), a ``colcon`` build and a launch file.
- HRI context represented with the **ROS4HRI** messages (``hri_msgs``) when the module deals with humans, or a proposed extension to the standard if you find a gap
  (see `proposing a change or extension <https://ros4hri.github.io/skills/index.html#proposing-a-change-extension-to-a-skill>`__).
- A DDS Enabler configuration file for NGSI-LD exposure through coraine, so IT systems can use the module's telemetry and operational data.
- A container (Dockerfile or Compose) with pinned versions, and a demo that runs without the physical robot when possible.

3. Show it works for people
---------------------------

- Results of the user evaluation (for example SUS, NASA-TLX or RULA) and their scope.
- Safety, privacy and the SSH checks that apply (see :ref:`ssh_framework`).

4. Make it reusable
-------------------

- An OSI-approved licence (``LICENSE``), and a clear boundary between open and proprietary parts.
- A ``README`` with a quick start, a ``CHANGELOG``, a tagged release and a named maintainer.
- The repository listed in the :ref:`module_catalogue` (open a pull request to this documentation).

.. tip::

   A good template is the `arise_poc_coraine <https://github.com/agileHRI/arise_poc_coraine>`__ repository:
   licence, changelog, contributing guide, code owners and tagged releases.
