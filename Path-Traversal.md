#### About
This vulnerability enables an attacker to read arbitrary files on the server that is running an application.

#### Proof of Concept
- Unix OS: Read the `/etc/passwd` file.
- Windows OS: Read the `\windows\win.ini` file.