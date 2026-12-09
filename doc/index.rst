rqt_msg
=======

``rqt_msg`` shows the fields of the ROS 2 message types: their names, their types, and the constants of the message.
It is an `rqt <https://docs.ros.org/en/rolling/p/rqt/>`_ plugin: it runs in its own window, or inside ``rqt`` next to other plugins.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-msg
   $ ros2 run rqt_msg rqt_msg

Choose a package and a message, click the ``+`` button, and expand the message:

.. image:: images/imu.png
   :alt: rqt_msg showing the fields of sensor_msgs/Imu
   :width: 700

Follow :doc:`tutorials` to look at the fields of an IMU message and of a battery message step by step.

.. toctree::
   :maxdepth: 2

   self
   tutorials
   Package information </standards>

1. Running it
-------------

* ``ros2 run rqt_msg rqt_msg`` opens ``rqt_msg`` in its own window.
* ``rqt -s rqt_msg`` does the same, from ``rqt``.
* ``rqt`` opens ``rqt``: add ``rqt_msg`` from ``Plugins > Topics > Message Type Browser``.

``rqt_msg`` doesn't need any running node: it reads the message types that are installed.
It has no command line options, and saves no settings.

2. Choosing a message
---------------------

* The first list has the packages that have a ``msg`` directory, sorted by name.
* The second list has the messages of the chosen package.
* The ``+`` button adds the chosen message to the tree.

To find a package or a message quickly, click the list, press ``Esc``, and type the start of its name.

Several messages can be added: each one is a ``Msg Root`` row.

3. Reading the tree
-------------------

Each row is a field, with three columns:

* ``Tree``: the name of the field.
* ``Type``: its type, like ``double``, ``string``, ``std_msgs/Header``, ``double[9]`` or ``sequence<geometry_msgs/Point>``.
* ``Path``: the path of the field in the message, like ``sensor_msgs/Imu/orientation/x``.
  It is the path to use after the name of the topic in other tools, like ``/imu/orientation/x`` in ``rqt_plot``.

Fields that are messages can be expanded. To expand a row and all its children, select it and press ``*``. ``-`` collapses it.

* A fixed size array, like ``double[9]``, has a row for each element: ``[0]`` to ``[8]``.
* A sequence, like ``sequence<geometry_msgs/Point>``, has no rows: it is empty by default.
* The constants of the message are the first rows of the message, as ``NAME=value``, with their type.

4. The context menu
-------------------

Right click a row:

* ``View Text`` opens a window with the definition of the type of the row, one field per line, like ``double[9] orientation_covariance``.
  For a field that is not a message, like ``double``, it only shows its type.
* ``Remove message`` removes a message from the tree. Select its ``Msg Root`` row first: see :ref:`Known issues`.

``View Text`` shows the fields only. ``ros2 interface show`` shows the full definition, with the comments, the constants and the default values:

.. code-block:: console

   $ ros2 interface show sensor_msgs/msg/Imu

.. _Known issues:

5. Known issues
---------------

* ``Remove message`` removes the message at the row number of the selected row, counted from the top: with a field of the second message selected, it can remove the first message.
  Select the ``Msg Root`` row of the message to remove.
* ``View Text`` does nothing on a sequence of messages, like ``sequence<visualization_msgs/Marker>``, and prints ``ModuleNotFoundError: No module named 'sequence<visualization_msgs'`` in the terminal.
  Add the message of the sequence, like ``visualization_msgs/Marker``, instead.
* ``rqt_msg`` needs ``get_message_constants_from_class()`` of ``rqt_py_common``, added by
  `rqt#371 <https://github.com/ros-visualization/rqt/pull/371>`_ after the release 2.0.5 of ``rqt``.
  With an older ``rqt_py_common``, the plugin doesn't load: ``ImportError: cannot import name 'get_message_constants_from_class'``.
