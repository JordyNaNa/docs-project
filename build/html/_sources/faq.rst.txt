FAQ
===

Frequently Asked Questions

Q: Can I run this on Windows?
A: Yes, CodeArena CLI supports Windows, macOS, and Linux. Ensure you have **Node.js** and the **JDK (Java Development Kit)** installed on your system.

Q: Is the code execution safe?
A: We use **Docker containers** to isolate code execution. We strictly recommend running this tool in a containerized environment (using the provided ``docker-compose.yml``) for maximum security.

Q: How do I add a new language?
A: You can extend the execution service in the **Node.js backend** (``codearena-server``) to support additional languages. You will also need to update the Docker configuration to include the necessary compilers or interpreters for the new language.