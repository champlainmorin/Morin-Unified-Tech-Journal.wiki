# Command Injection Article
Command injection is where an unsecured text input or insecure URL encoding is able to be exploited to run unsigned code. This can be done in a variety of ways, but it mostly involves feeding an exploitable input field with desired input in order to then masquerade in another command that you actually want to run, but the former is not always necessary. Here’s an example of command injection:

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/d3e2ed4c-0852-4b53-89fa-9bdf45c3e7f8)

In this above example, the search term was “| cat /etc/passwd”, this was then fed into a larger command that is supposed to search through a file for text results. However, it is insecure, and allowed characters like “|” through, which in Linux allows a user to pipe the output of one command to the input of another. So what this means is that the attacker was piping an assumed output to the command that was listed after, but since there was nothing to pipe, it just ran the next command as written, which was “cat /etc/passwd”. Since it was insecure, the PHP script simply thought nothing of the new and strange input, and ran the command that was written, thereby completing the command injection.

## Commands Used
`php -S 127.0.0.1:9000` to host a php server on a port.