Configuration Guide
===================

Environment Variables
---------------------
You can configure the application using a ``.env`` file in the project root.

* ``NODE_ENV``: Set to ``development`` for debug mode or ``production`` for deployment.
* ``PORT``: The port number the web server listens on (default: 3000).
* ``DATABASE_URL``: Connection string for the database (used by the backend server).
* ``JWT_SECRET``: Secret key used for signing authentication tokens.

Default Settings
----------------
By default, the application is configured to execute **JavaScript** and **Java** code.
(Note: Python and C are not supported).

To run Java code, ensure that the **JDK (Java Development Kit)** is installed and accessible in your system path.