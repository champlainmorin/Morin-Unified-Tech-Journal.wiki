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