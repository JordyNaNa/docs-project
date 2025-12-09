FAQ
===

Frequently Asked Questions

Q: Can I run this on Windows?
A: Yes, CodeArena CLI supports Windows, macOS, and Linux. Ensure you have the necessary compilers installed.

Q: Is the code execution safe?
A: We use basic subprocess isolation, but strictly recommend running this tool in a local or containerized environment (Docker) for maximum security.

Q: How do I add a new language?
A: You can extend the ``Executor`` class in the backend to support additional languages like C++ or Ruby.