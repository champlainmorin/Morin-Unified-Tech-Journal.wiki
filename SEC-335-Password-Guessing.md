# CEWL The Webcrawler/Scraper

CEWL is a good tool to get words off of a website or given webpage in order to create a wordlist for password guessing. It has a simple yet powerful syntax, and the format I used was the following: 

```bash
cewl -d 1 [specific webpage here, like 10.0.5.21/bios/frodo] > output.txt
```

## Helpful Regex for Getting Capitalized Input

Regex tester/editor: https://regex101.com/

Regex for getting only capitalized words:

```bash
[A-Z][a-z]*
```

I used this regex with the above cewl syntax to get the following command:

```bash
cewl -d 1 10.0.5.21/bios/frodo | grep -E "[A-Z][a-z]*" > output.txt
```

# RSMangler, the obfuscation generation tool

RSMangler will take a wordlist and then generate a lot of different variations of those words by mangling by using methods like 13375p34k or appending/prepending numbers or years to the words. This then creates a massive wordlist. There is one parameter that I disabled however, as it made the result exponential from the number of words input, and that was the -p permutations flag. This flag tries every combination of words given to generated mangled version of all permutations of the word. I also knew the password was going to be between 9 to 12 characters, so in total I used the following syntax:

```bash
rsmangler --file output.txt --output mangled.txt -x 12 -m 9 -p
```

The -x specifies the max password length, and the -m the minimum. -p disables permutations. 

# Issues had

Only real issue I continuously run into is time-management, as guessing takes a lot of time, especially ssh do to the nature of the protocol. This means I work late and have to let hydra run for hours into the night in order to get the results I need.

# Reflection

I don't believe my passwords are guessable, as I have begun to embrace passphrases over passwords, and most of them are not repeated throughout many systems and services. They're also not listed in rockyou or any other wordlist I have found. I can definitely improve simply by making longer and more nonsensical phrases as passwords. I am using long passwords, so that is something I am doing right!