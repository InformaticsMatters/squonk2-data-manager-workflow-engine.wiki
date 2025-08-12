Jobs and Workflows are executed by users in a Data Manager **Project** for which they have *editorial* authority. When a user creates a project the Data Manager creates a *project volume* where files (and Datasets) can be deposited.

When a user executes a Workflow the project needs to be named. 

Each workflow **step** results in the execution of a Data Manager Job **Instance**, a kubernetes `Pod`_ used for the Job's container image. Instances do not have access to the project's files directly. Instead, when an instance is created, a sub-directory within the chosen project volume is also created. This instance-specific volume is mounted into the instance Pod at a point declared in the Job definition (typically ``/work``). This prevents instances from having any access to the parent directory (the project directory).

Accessing project files (workflow inputs)
-----------------------------------------
Any step that needs to access a project-level file needs to declare the file in the workflow ``variable-mapping`` ``inputs`` array.

Writing project files (workflow outputs)
----------------------------------------

.. _pod: https://kubernetes.io/docs/concepts/workloads/pods/
