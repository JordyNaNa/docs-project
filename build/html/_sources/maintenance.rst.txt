Maintenance and Troubleshooting
===============================

Routine Maintenance
-------------------
* **Log Cleaning**: Check the application logs periodically and clear old entries if necessary.
* **Update Dependencies**: Run ``npm outdated`` to check for package updates, and ``npm update`` to apply them.

Common Issues
-------------
**Error: "javac" or "java" command not found**
* Ensure the **JDK (Java Development Kit)** is installed and added to your system's PATH environment variable.

**Server fails to start**
* Check if port **3000** (or the port defined in your ``.env`` file) is already in use by another application.
* Verify that you have installed all dependencies using ``npm install``.