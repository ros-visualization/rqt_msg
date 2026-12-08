Tutorial
========

A robot publishes its IMU on ``/imu``, with the type ``sensor_msgs/msg/Imu``, and its battery on ``/battery``, with ``sensor_msgs/msg/BatteryState``.
This tutorial uses ``rqt_msg`` to find the fields of these two messages, before writing a node that reads them.
No node needs to run: ``rqt_msg`` reads the installed message types.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-msg

Source ROS 2 in the terminal.

1. Start rqt_msg
----------------

.. code-block:: console

   $ ros2 run rqt_msg rqt_msg

The window opens with the first package with messages, in alphabetical order, and its first message.

2. Add the IMU message
----------------------

* Click the first list, press ``Esc``, and type ``sensor_msgs``: the list jumps to ``sensor_msgs``.
* Click the second list, press ``Esc``, and type ``Imu``.
* Click the ``+`` button.

A ``Msg Root`` row appears, with the type ``sensor_msgs/Imu``.
Click it, and press ``*`` to expand all its fields:

.. image:: images/imu.png
   :alt: rqt_msg showing the fields of sensor_msgs/Imu
   :width: 700

* ``header`` is a ``std_msgs/Header``, with a ``stamp`` and a ``frame_id``.
* ``orientation`` is a ``geometry_msgs/Quaternion``: ``x``, ``y``, ``z`` and ``w``.
* ``orientation_covariance`` is a ``double[9]``: a row for each of its 9 elements.

The ``Path`` column gives the path of each field: on the topic ``/imu``, the ``w`` of the orientation is ``/imu/orientation/w``.

3. View the definition as text
------------------------------

Right click the ``Msg Root`` row, and choose ``View Text``:

.. image:: images/view_text.png
   :alt: The Message Viewer window, with the fields of sensor_msgs/Imu
   :width: 500

It is the list of the fields of the message. Right click the ``header`` row, and choose ``View Text``: it shows the fields of ``std_msgs/Header``.

The same fields, with the comments, are shown by the command below. It writes ``float64`` where ``rqt_msg`` writes ``double``: they are the same type.

.. code-block:: console

   $ ros2 interface show sensor_msgs/msg/Imu

4. Look at the constants of the battery message
-----------------------------------------------

Collapse the IMU message: click its ``Msg Root`` row and press ``-``.
Choose ``BatteryState`` in the second list, and click ``+``. Click its ``Msg Root`` row, and press ``*``:

.. image:: images/battery_state.png
   :alt: rqt_msg showing the constants and the fields of sensor_msgs/BatteryState
   :width: 700

The first rows are the constants of the message, with their value and type.
``power_supply_status`` is a ``uint8``: its value is one of the ``POWER_SUPPLY_STATUS_*`` constants, like ``POWER_SUPPLY_STATUS_CHARGING=1``.

5. Remove the messages
----------------------

Right click any row of ``BatteryState``, like one of its constants, and choose ``Remove message``. Then do the same for ``Imu``.
The tree is empty again.
