.. _module_catalogue:

Module catalogue
================

This page lists the open assets of the ARISE Framework and where they were validated.
Use it to find a module that already provides the skill you need, before writing your own.

- **Base components** are the framework itself.
- **TEF modules** implement the skills of the TEF missions (see the *mission → task → skill* model of the Agile HRI Starter Kit).
- **Experiment modules** were released by the open-call experiments at the end of their project.

.. note::

   Each repository states its own licence and maturity. To add or update a module, see :ref:`arise_ready`.

Base components
---------------

.. list-table::
   :header-rows: 1
   :widths: 17 33 13 12 25

   * - Component
     - Function
     - Owner
     - Licence
     - Repository / docs
   * - Vulcanexus
     - ROS 2 distribution with newer Fast DDS, HRI and AI tools
     - eProsima
     - Apache-2.0
     - `docs.vulcanexus.org <https://docs.vulcanexus.org/en/latest/>`__
   * - Fast DDS
     - OMG DDS implementation used by ROS 2
     - eProsima
     - Apache-2.0
     - `eProsima/Fast-DDS <https://github.com/eProsima/Fast-DDS>`__
   * - Vulcanexus HRI
     - Face, body, speech and emotion modules on keyed topics
     - eProsima
     - Apache-2.0
     - `eProsima/agile-hri <https://github.com/eProsima/agile-hri>`__
   * - DDS Enabler
     - DDS / ROS 2 ⇄ NGSI-LD bridge (topics, services, actions)
     - eProsima
     - Apache-2.0
     - `eProsima/DDS-Enabler <https://github.com/eProsima/DDS-Enabler>`__
   * - coraine
     - NGSI-LD context broker with DDS bridge and history (TRoE)
     - SEAMWARE
     - Apache-2.0
     - `SEAMWARE/coraine <https://github.com/SEAMWARE/coraine>`__
   * - ROS4HRI standard
     - How to represent humans in ROS 2 (REP-155): topics, kinematic model, frames
     - PAL Robotics
     - open standard
     - `ROS4HRI standard <https://ros4hri.github.io/standard.html>`__
   * - ROS4HRI packages
     - Core libraries and messages, face, body and voice perception, person tracking, visualisation tools
     - PAL Robotics
     - Apache-2.0 (core packages)
     - `ROS4HRI packages <https://ros4hri.github.io/packages.html>`__
   * - ROS4HRI skill definitions
     - Standard skill interfaces (communication, interaction, manipulation, motions, navigation) to build interoperable applications
     - PAL Robotics
     - open specification
     - `ROS4HRI skills <https://ros4hri.github.io/skills/index.html>`__
   * - IoT Agent OPC UA
     - OPC UA machines → NGSI-LD
     - Engineering
     - AGPL-3.0
     - `iotagent-opcua <https://github.com/Engineering-Research-and-Development/iotagent-opcua>`__
   * - DDS NGSI-LD Mapper
     - Generates the DDS bridge mapping and the NGSI-LD ``@context`` from a discovery inventory (CLI, wizard, web UI, Smart Data Models)
     - Engineering
     - GPL-3.0
     - `dds-ngsild-mapper <https://github.com/Engineering-Research-and-Development/dds-ngsild-mapper>`__ · :ref:`tutorial <dds_ngsild_mapper_tutorial>`
   * - ARISE PoC (original)
     - Orion-LD based demo platform with OPC UA and ROS 2
     - Engineering
     - AGPL-3.0
     - `arise-poc <https://github.com/Engineering-Research-and-Development/arise-poc>`__
   * - ARISE PoC with coraine
     - Turtles, OPC UA, Grafana and c³ demo
     - SEAMWARE
     - Apache-2.0
     - `agileHRI/arise_poc_coraine <https://github.com/agileHRI/arise_poc_coraine>`__ (v0.2.0)
   * - SSH toolkit
     - Ethical principles, compliance guidance, ethical impact assessment
     - Demos Helsinki
     - open access
     - `arise-ssh.info <https://arise-ssh.info/>`__

.. admonition:: Open and commercial parts

   Everything above is open source or open access. eProsima also offers **Fast DDS Pro** (for example, adaptive congestion control), a commercial add-on.
   It was evaluated with the open ARISE benchmarking framework, but no ARISE module requires it.

TEF modules
-----------

.. list-table::
   :header-rows: 1
   :widths: 14 9 26 26 25

   * - TEF
     - Challenge
     - Module
     - Skill it provides
     - Repository
   * - TEF1 · CARTIF
     - CH2
     - Vision matching
     - Visual detection and matching of the requested product; Orion-LD and Grafana integration
     - `cartifactory-vision-matching <https://github.com/Fundacion-CARTIF/cartifactory-vision-matching>`__
   * - TEF1 · CARTIF
     - CH1
     - Operator tracking
     - Multimodal operator tracking based on ROS4HRI
     - `cartifactory-operator-tracking <https://github.com/Fundacion-CARTIF/cartifactory-operator-tracking>`__
   * - TEF2 · INTELLIMECH
     - CH3
     - arise_ergo
     - Ergonomic assessment: RGB-D → RULA/REBA score and alert level
     - `JOiiNT-LAB/arise_ergo_dckr <https://github.com/JOiiNT-LAB/arise_ergo_dckr>`__
   * - TEF2 · INTELLIMECH
     - CH4
     - llm_app
     - Natural-language robot control (voice or text, EN/IT, 7 intents)
     - not public yet
   * - TEF2 · INTELLIMECH
     - CH4
     - generic_arm_controller
     - Robot-agnostic manipulation (UR10e, Franka FR3)
     - `JOiiNT-LAB/generic_arm_controller <https://github.com/JOiiNT-LAB/generic_arm_controller>`__
   * - TEF3 · PAL Robotics
     - CH5, CH6
     - rpk and interaction simulator
     - Skill-based application model; HRI simulation
     - not public yet
   * - TEF4 · POLIMI
     - CH7
     - PrepStation (GPL-3.0)
     - Observe the PCB, detect components, unify DDS and OPC UA data in the context broker
     - `Industry40Lab/PrepStation <https://github.com/Industry40Lab/PrepStation>`__
   * - TEF4 · POLIMI
     - CH8
     - ARISE-CH8 module (MIT)
     - 3D posture assessment, adaptive holding height, gesture trim
     - `Industry40Lab/ARISE-CH8-TEF4-REUSABLE-MODULE <https://github.com/Industry40Lab/ARISE-CH8-TEF4-REUSABLE-MODULE>`__

Experiment modules (Open Call 1)
--------------------------------

The 13 Open Call 1 experiments finished in June 2026. Each released at least one reusable module.
The *mentoring TEF* is the facility that followed the experiment; full results are in the `impact stories <https://arise-middleware.eu/arise-experiments/>`__.

.. list-table::
   :header-rows: 1
   :widths: 14 14 34 38

   * - Experiment
     - Mentoring TEF
     - What it adds
     - Repositories
   * - RAPSEB
     - TEF2
     - Robotic epoxy spraying; robot + FIWARE production monitoring
     - `robotic_arm_spraying_jazzy <https://github.com/Parity-Platform/robotic_arm_spraying_jazzy>`__ · `rapseb-fiware <https://github.com/Parity-Platform/rapseb-fiware>`__
   * - SUNRISE
     - TEF2
     - Wearable gesture + voice teaching of robot jobs
     - `Tactigon-Sunrise <https://github.com/TactigonTeam/Tactigon-Sunrise>`__
   * - RISES
     - TEF2
     - LiDAR human detection and intrusion stop for forklifts
     - `SLAPStack/rises <https://github.com/SLAPStack/rises>`__
   * - HERMES
     - TEF1
     - ERP (Odoo) orders and inventory as NGSI-LD entities and ROS 2 topics
     - `hermes-odoo-adapter <https://github.com/Ampero-SRL/hermes-odoo-adapter>`__
   * - HEROX
     - TEF1
     - 3D perception and voice modules for shared spaces
     - `herox <https://github.com/SORTECH-2030/herox>`__ · `herox-vision-module <https://github.com/neurofai-lab/herox-vision-module>`__ · `herox-voice-module <https://github.com/neurofai-lab/herox-voice-module>`__
   * - I-GENIUS
     - TEF1
     - Robot trajectories from video demonstrations
     - `I-Genius <https://github.com/MyWai-AI/I-Genius>`__
   * - CORA
     - TEF3
     - Face perception and speech audio processing (ROS4HRI)
     - `EutHRIFaces <https://github.com/Eurecat/EutHRIFaces>`__ · `eut_speech_audio_processing <https://github.com/Eurecat/eut_speech_audio_processing>`__
   * - EMBRACE
     - TEF3
     - Gesture and posture recognition for group activities
     - `embrace_gesture <https://github.com/iBreve/embrace_gesture>`__ · `embrace_posture <https://github.com/iBreve/embrace_posture>`__
   * - HARMONY
     - TEF3
     - Packaging assistance
     - `hpcbg/harmony <https://github.com/hpcbg/harmony>`__
   * - KIRO
     - TEF4
     - Tool detection, posture-aware handover, human-aware navigation; new ROS4HRI message types
     - `arise-kiro-cv-tool <https://github.com/nkardaris/arise-kiro-cv-tool>`__ · `kiro_nav <https://github.com/andvatistas/kiro_nav>`__ · `human_detection_fusion <https://github.com/nikolaslps/human_detection_fusion>`__ · `kiro_handover_* <https://github.com/nikolaslps/kiro_handover_calculation>`__
   * - VITAWELD
     - TEF4
     - Conversational AI agent that never blocks robot motion
     - `vitaweld-conversational-ai-agent-module <https://github.com/rovimatica/vitaweld-conversational-ai-agent-module>`__
   * - AUTOMATHA
     - TEF4
     - Laser scan → mesh → robot path on non-planar parts
     - `mesh_node <https://github.com/EurekaSystem/mesh_node>`__ · `ljs_interface <https://github.com/EurekaSystem/ljs_interface>`__
   * - ROBIN
     - TEF4
     - Filtered shop-floor telemetry and operator UI
     - `open-robin <https://github.com/3D-Components/open-robin>`__

Open Call 2 modules (13 experiments) will be added when they are released.
