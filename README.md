# WindowsProcInjection1
My foray into process injection via the Windows API. Spawns and injects reverse shell into notepad

This is an extremely simple example that does the very basic, ya know, spawns notepad, gets a handle, allocates memory in the process, injects shellcode, and creates a remote thread starting at that position.

This uses the Windows API and injects normal, non-obfuscated shellcode. There is nearly no defense evasion.

SHA-256 Hash: 90ef56a114631c8aac6ad29a76afcd4754124567c3225dd69c7799f043563c7a
