Technical Overview
==================

Architecture
------------
CodeArena CLI follows a standard Model-View-Controller (MVC) pattern.

* **Frontend**: HTML5, CSS3, JavaScript for the interactive terminal interface.
* **Backend**: Python (Flask/Django) handles requests and code execution logic.
* **Sandbox**: Uses isolated subprocesses to safely execute user-submitted code.

Core Components
---------------
* **Command Parser**: Interprets simulated shell commands (ls, cd, mkdir).
* **Compiler/Interpreter Interface**: Bridges the web interface with local compilers (GCC, Python interpreter).