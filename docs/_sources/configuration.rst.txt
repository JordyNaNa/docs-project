Configuration Guide
===================

Environment Variables
---------------------
You can configure the application using a ``.env`` file or environment variables.

* ``DEBUG``: Set to ``True`` for development mode.
* ``PORT``: The port number the server listens on (default: 5000).
* ``SECRET_KEY``: Used for session security.

Default Settings
----------------
By default, the application allows execution of C and Python code. To enable Java support, ensure JDK is installed and update ``config.py``.