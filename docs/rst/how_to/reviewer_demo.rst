.. _reviewer_demo:

ARISE demo in five minutes
==========================

This page shows the ARISE Framework end to end in five minutes: a ROS 2 robot becomes visible to IT systems, with history, dashboards and alarms, without changing the robot code.
It is a shortened version of :ref:`arise_poc_coraine`.

What you will see
-----------------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Step
     - What it shows
   * - Three ROS 2 turtles move
     - Robots publishing on ROS 2 / DDS (Vulcanexus, keyed topics: one topic, one instance per turtle)
   * - Each turtle is an NGSI-LD entity
     - The DDS bridge of coraine maps ROS 2 data to the standard ETSI NGSI-LD API, from configuration only
   * - Grafana shows live and historical data
     - Every change is kept (TRoE history); IT tools read it with SQL or the NGSI-LD temporal API
   * - c³ shows the cell as a live graph
     - Robot cell → arena → turtles, updated live
   * - An alarm fires when a turtle reaches a wall
     - Context data drives operator notifications
   * - An OPC UA press appears next to the turtles
     - Machines (OT) and robots in one model

Run it
------

.. code-block:: bash

   git clone --branch v0.2.0 https://github.com/agileHRI/arise_poc_coraine.git
   cd arise_poc_coraine
   docker compose up -d --build

Then start and move the turtles (Steps 4 and 5 of :ref:`arise_poc_coraine`), open Grafana on http://localhost:3000 and c³ as described in Step 8.
Query an entity like any IT system would:

.. code-block:: bash

   curl -s "localhost:1026/ngsi-ld/v1/entities?type=Turtle"

.. tip::

   For a live session, start the services and pull the images beforehand, so the demo does not depend on the network.
