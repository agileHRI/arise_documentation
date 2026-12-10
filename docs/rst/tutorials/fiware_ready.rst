.. _tutorials_fiware_ready:

Make your ROS 2 Application FIWARE-ready with the ARISE Mapping Tool
====================================================================

Expose the topics, services and actions of your robot as NGSI-LD entities: generate the mapping with the tool, or write it by hand to see how it works.

.. grid:: 1 1 2 2
   :gutter: 3

   .. grid-item-card:: Connect my ROS 2 robot
      :link: ros2_fiware_basic_app
      :link-type: ref

      Publish a ROS 2 topic and read it as an NGSI-LD entity in coraine. Start here: the next tutorials build on it.

   .. grid-item-card:: Call ROS 2 services from coraine
      :link: ros2_fiware_services_app
      :link-type: ref

      Expose a ROS 2 service as an NGSI-LD attribute and call it from the context broker.

   .. grid-item-card:: Call ROS 2 actions from coraine
      :link: ros2_fiware_actions_app
      :link-type: ref

      Send a goal to a ROS 2 action from coraine, and follow its feedback, status and result over time.

   .. grid-item-card:: Generate the mapping with the DDS NGSI-LD Mapper
      :link: dds_ngsild_mapper_tutorial
      :link-type: ref

      Build the DDS bridge mapping and the NGSI-LD ``@context`` from what your robot publishes, and align it with Smart Data Models. By Engineering.

.. toctree::
   :hidden:

   ros2_fiware_basic_app
   ros2_fiware_services_app
   ros2_fiware_actions_app
   dds_ngsild_mapper
