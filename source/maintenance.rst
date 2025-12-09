Maintenance and Troubleshooting
===============================

Routine Maintenance
-------------------
* **Log Cleaning**: Check the ``/logs`` directory periodically and remove old execution logs.
* **Update Dependencies**: Run ``pip list --outdated`` to check for library updates.

Common Issues
-------------
**Error: "GCC not found"**
* Ensure GCC is added to your system's PATH environment variable.

**Server fails to start**
* Check if port 5000 is already in use by another application.