Technical Overview
==================

Architecture
------------
CodeArena CLI follows a modern monolithic architecture divided into three main components:

* **Frontend (Web)**: Built with **Next.js** (`codearena-web`), providing a responsive user interface for the platform.
* **Backend (Server)**: Built with **Node.js** and **Express** (`codearena-server`), handling API requests, authentication, and database interactions.
* **CLI**: Built with the **oclif** framework (`codearena-cli`), allowing users to interact with the platform directly from the terminal.

Core Components
---------------
* **Infrastructure**: Uses **Docker** to containerize the application and provide isolated environments for code execution.
* **Execution Engine**: Supports compiling and running **Java** and **JavaScript** code securely.
* **Database**: Uses an ORM (Sequelize) for structured data management and persistence.