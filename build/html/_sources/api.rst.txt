API Reference
=============

This section details the REST API endpoints available in CodeArena CLI.

Execute Code
------------
**POST** ``/api/execute``

Executes the provided code snippet and returns the output.

* **Request Body (JSON):**

  .. code-block:: json

     {
       "language": "javascript",
       "code": "console.log('Hello, CodeArena!');"
     }

  .. note::
     Supported values for ``language`` are **"javascript"** and **"java"**.

* **Response (JSON):**

  .. code-block:: json

     {
       "status": "success",
       "output": "Hello, CodeArena!"
     }