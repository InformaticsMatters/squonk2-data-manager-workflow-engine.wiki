Setting the variable map (a Python dictionary of Step variable names and values) is probably the most complex part of  workflow execution. Steps (Jobs) are launched using the **InstanceLauncher** class object that is provided when the engine is initialised. The ``launch()`` method of this object takes a **LaunchParameters** object where variables can either be provided in the ``specification`` or separately using the launch parameters``specification_variables`` member: -

.. code-block:: python

    # Provide variables in the launch parameters specification
    launch_parameters.specificaion["variables"] = step_variables
    # ...or specification_variables.
    # These variables "replace" any specification variables.
    launch_parameters. specification_variables = step_variables

With some examples, we'll now explore the process of collecting together a step's variables, which involves inspecting the **RunningWorkflow** record, the step's ``input``, ``options`` and ``outputs``, and the workflow's ``variable-mapping``.
