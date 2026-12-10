.. _getting_started:

Getting Started
===============

See the ARISE middleware working
--------------------------------

.. grid:: 1 1 2 2
   :gutter: 3

   .. grid-item-card:: Run the ARISE PoC
      :link: arise_poc_coraine
      :link-type: ref

      Three ROS 2 turtles become NGSI-LD entities in coraine, with live dashboards in Grafana and alarms in c³.

Build HRI applications with ROS4HRI and Vulcanexus HRI
------------------------------------------------------

Vulcanexus HRI builds on the ROS4HRI messages and extends them with DDS keys, so ROS4HRI concepts and applications carry over.
Start with ROS4HRI; use Vulcanexus HRI when there are many people or the network is constrained.

.. grid:: 1 1 2 2
   :gutter: 3

   .. grid-item-card:: ROS4HRI

      REP-155 messages, perception packages and the skill-based application model, by PAL Robotics.

      :ref:`Overview <ros4hri>` · `Tutorials <https://ros4hri.github.io/tutorials.html>`__

   .. grid-item-card:: Vulcanexus HRI

      Face, body, emotion and speech modules on DDS keyed topics, by eProsima.

      :ref:`Overview <vulcanexus_hri>` · `Tutorials <https://docs.vulcanexus.org/en/latest/rst/tutorials/hri/hri_tutorials.html>`__

   .. grid-item-card:: VulcanAI

      Control ROS 2 robots with natural-language commands through LLM-based agents, by eProsima (beta).

      `Tutorials <https://docs.vulcanexus.org/en/latest/rst/tutorials/vulcanai/vulcanai_tutorials.html>`__

   .. grid-item-card:: From zero to an LLM-driven robot
      :link: https://ros4hri.github.io/tutorials/interactive-social-robots/zero-to-llm.html

      An end-to-end, hands-on ROS4HRI tutorial by PAL Robotics.

Make your ROS 2 application FIWARE-ready with the ARISE mapping tool
--------------------------------------------------------------------

Expose the topics, services and actions of your robot as NGSI-LD entities: generate the mapping with the tool, or write it by hand to see how it works.

.. grid:: 1 1 2 2
   :gutter: 3

   .. grid-item-card:: Generate the mapping with the DDS NGSI-LD Mapper
      :link: dds_ngsild_mapper_tutorial
      :link-type: ref

      Build the DDS bridge mapping and the NGSI-LD ``@context`` from what your robot publishes, and align it with Smart Data Models. By Engineering.

   .. grid-item-card:: Connect my ROS 2 robot
      :link: ros2_fiware_basic_app
      :link-type: ref

      Publish a ROS 2 topic and read it as an NGSI-LD entity. Then continue with services and actions in the :doc:`tutorials <../tutorials/tutorials>`.
