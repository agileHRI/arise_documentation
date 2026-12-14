.. _arise-framework-docs:

ARISE Framework documentation
=============================

The **ARISE Framework** is an open-source, all-in-one middleware for **industrial human-robot interaction (HRI)**.
It lets robots, people and IT systems work together on the shop floor, and it brings ethics and human-centricity into the same development process.

It combines:

- **Vulcanexus** and **Fast DDS** (eProsima): ROS 2 communication for robots and perception modules, with tools such as VulcanAI;
- **ROS4HRI** (PAL Robotics) and **Vulcanexus HRI** (eProsima): standard interfaces and modules to represent the people a robot interacts with;
- **coraine** and the **DDS Enabler** (SEAMWARE, eProsima): an NGSI-LD context broker that makes robot data available to IT systems, digital twins and dashboards;
- **FIWARE components and NGSI-LD integration** (SEAMWARE, Engineering): connectors to industrial machines and enterprise systems;
- the **ARISE SSH Framework** (Demos Helsinki): principles, compliance guidance and an ethical impact assessment for human-centric HRI.

The framework is validated in four **Testing and Experimentation Facilities (TEFs by CARTIF, PAL, Intellimech, Polimi)** and by the **26 experiments** funded through the ARISE open calls.

.. grid:: 1 2 2 2
   :gutter: 3

   .. grid-item-card:: :octicon:`rocket` Getting Started
      :link: getting_started
      :link-type: ref

      How the documentation is organised, and a suggested path for your first visit.

   .. grid-item-card:: :octicon:`stack` Framework at a glance
      :link: project
      :link-type: ref

      The layers of the framework, who maintains each part, and how they fit together.

   .. grid-item-card:: :octicon:`package` Module catalogue
      :link: module_catalogue
      :link-type: ref

      Every open module: what it does, licence, repository, and where it was validated.

   .. grid-item-card:: :octicon:`people` AgileHRI Community
      :link: agile_hri
      :link-type: ref

      Join the community, reuse validated assets, and contribute your own module.

Contents
--------

.. toctree::
   :titlesonly:
   :maxdepth: 1

   rst/getting_started/getting_started
   rst/arise_framework/arise_framework
   rst/tutorials/tutorials
   rst/how_to/how_to
   rst/agile_hri/agile_hri
   rst/contribute/contribute
   rst/reference/reference




