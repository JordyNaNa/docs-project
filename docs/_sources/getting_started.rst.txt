Getting Started
===============

This section guides you through the installation and setup process for CodeArena CLI.

.. note::
   CodeArena CLI is built with **Node.js**. It currently supports **JavaScript** and **Java** only.

Prerequisites
-------------
Before installing CodeArena CLI, ensure you have the following installed:

* **Node.js (v18+)**: Required to run the CLI and server.
* **Java Development Kit (JDK 11+)**: Required to compile and run Java code snippets.
* **Git**: Needed to clone the repository.

Installation
------------
Follow these steps to set up the CLI environment locally:

1. **Clone the repository:**

   .. code-block:: bash

      git clone https://github.com/UsmanovMahmudkhan/CoreArenaCLI.git
      cd CoreArenaCLI

2. **Install and Setup CLI:**

   Navigate to the CLI directory and install dependencies.

   .. code-block:: bash

      cd codearena-cli
      npm install

3. **Build and Link:**

   Build the project and link the binary globally to use the ``codearena-cli`` command.

   .. code-block:: bash

      npm run build
      npm link

4. **Verify Installation:**

   Check if the CLI is installed correctly by running the help command.

   .. code-block:: bash

      codearena-cli --help