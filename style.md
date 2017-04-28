This page records notes about coding style for consistency in the project.

# Errors

When I started writing `pyani`, I didn't think much about error reporting. After a while I've developed some views on what works well and what doesn't. They're up for discussion, obviously…

* As a rule of thumb, scripts should report errors/warnings through a `logger`; 'backend' code should raise errors instead - where we currently pass a logger into the backend code, that's legacy poor coding on my part.