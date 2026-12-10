.. _project:

ARISE Framework
===============

The ARISE Framework has **two pillars**. The **technical framework** makes robots, people and IT systems interoperate through open standards:
ROS 2 and DDS on the robot side, ROS4HRI to represent the people the robot interacts with, and NGSI-LD on the IT side. The **SSH framework** makes the resulting applications ethical, compliant and human-centric by design.
Both pillars meet in the four **Testing and Experimentation Facilities (TEFs)**, where they are integrated into real industrial cells,
and in the **Agile HRI Starter Kit**, which packages them so that a new team can start from a working base.

Framework at a glance
---------------------

.. raw:: html

   <div class="arise-stack">
     <div class="row"><div class="lbl c-orange">Applications</div>
       <div class="boxes">
         <div class="bx"><b>TEF use cases</b><small>4 TEFs · 8 industrial challenges</small></div>
         <div class="bx"><b>Open-call experiments</b><small>26 experiments · reusable modules</small></div>
         <div class="bx"><b>IT / digital twins</b><small>MES, ERP, Grafana, c³</small></div>
       </div></div>
     <div class="row"><div class="lbl c-dteal">Context &amp; IT/OT</div>
       <div class="boxes">
         <div class="bx"><b>coraine</b><small>NGSI-LD context broker · SEAMWARE</small></div>
         <div class="bx"><b>DDS Enabler</b><small>DDS ⇄ NGSI-LD · eProsima</small></div>
         <div class="bx"><b>OPC UA &amp; FIWARE</b><small>IoT Agent, data models · Engineering</small></div>
       </div></div>
     <div class="row"><div class="lbl c-purple">People (HRI)</div>
       <div class="boxes">
         <div class="bx"><b>ROS4HRI</b><small>REP-155 interfaces, skills · PAL Robotics</small></div>
         <div class="bx"><b>Vulcanexus HRI</b><small>HRI on keyed topics · eProsima</small></div>
       </div></div>
     <div class="row"><div class="lbl c-teal">Communication</div>
       <div class="boxes">
         <div class="bx"><b>Vulcanexus</b><small>ROS 2 distribution · eProsima</small></div>
         <div class="bx"><b>Fast DDS</b><small>OMG DDS · eProsima</small></div>
         <div class="bx"><b>Tools</b><small>DDS Monitor, benchmarking, VulcanAI</small></div>
       </div></div>
     <div class="side"><b>SSH framework (cross-cutting) · Demos Helsinki</b> — 8 ethical principles · legislation and standards (AI Act, GDPR, Machinery) · collaborative design tools · Ethical Impact Assessment for every experiment</div>
   </div>

Read it bottom-up: robots and perception modules talk over **ROS 2 / DDS**; people are represented with the **ROS4HRI** interfaces;
the **DDS Enabler** turns selected ROS 2 topics, services and actions into **NGSI-LD** entities in **coraine**, where IT applications, dashboards and digital twins use them through a standard ETSI API.
The SSH framework applies to every layer.

Components
----------

.. list-table::
   :header-rows: 1
   :widths: 18 34 16 14 18

   * - Component
     - What it does in ARISE
     - Maintainer
     - Licence
     - Docs
   * - Vulcanexus / Fast DDS
     - ROS 2 distribution with a newer Fast DDS, keyed topics, Discovery Server, Easy Mode
     - eProsima
     - Apache-2.0
     - :doc:`vulcanexus/vulcanexus`
   * - Vulcanexus HRI
     - Face, body, speech and emotion modules on DDS keyed topics, ROS4HRI-compatible API
     - eProsima
     - Apache-2.0
     - :ref:`vulcanexus_hri`
   * - ROS4HRI
     - Standard representation of humans (REP-155), skills and tools
     - PAL Robotics
     - Apache-2.0 (core packages)
     - :doc:`ros4hri`
   * - coraine
     - NGSI-LD context broker with built-in DDS bridge and history
     - SEAMWARE
     - Apache-2.0
     - :ref:`coraine_how_to`
   * - DDS Enabler
     - Bridge between DDS / ROS 2 and NGSI-LD, both directions
     - eProsima
     - Apache-2.0
     - :ref:`fiware_components`
   * - IoT Agent OPC UA, ARISE PoC
     - Connects OPC UA machines; original PoC platform
     - Engineering
     - AGPL-3.0
     - :ref:`how_to_arise_poc`
   * - SSH Framework
     - Principles, compliance, ethical impact assessment
     - Demos Helsinki
     - open access
     - :ref:`ssh_framework`

All components are listed with their repositories in the :ref:`module_catalogue`.

From framework to impact
------------------------

- **TEFs.** Each TEF owns two industrial challenges and decomposes them into *missions → tasks → skills*. The skills are implemented as open modules on this framework (see the :ref:`module_catalogue`).
- **Experiments.** The open-call experiments start from the framework instead of from scratch. In Open Call 1, all 13 experiments built on ROS 2 and DDS, 11 shared data through NGSI-LD and 11 used the ROS4HRI interfaces.
- **Ecosystem.** Validated modules go into the Agile HRI Starter Kit and the AgileHRI Commons; requirements from the experiments go back to the standards (ETSI NGSI-LD, OMG DDS, ROS REPs).

In this section
---------------

.. toctree::
   :titlesonly:
   :maxdepth: 1

   vulcanexus/vulcanexus
   fiware_components
   ros4hri
   ssh_framework
   modules
