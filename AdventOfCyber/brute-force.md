# Brute-force attack

```sh
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt
```

Breaking that down in simple terms:

gobuster dir - search for hidden folders and files
-u http://MACHINE_IP - here's the website to check
-w /usr/share/wordlists/dirb/common.txt - here's the list of names to try

Gobuster runs down the list, trying each name in turn, and prints a result every time it gets a real answer back instead of "page not found."

```sh
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env
```
This command will look up exposed files instead of a folder. The new -x env flag tells Gobuster to also try every name on the list with .env stuck on the end, like config.env or backup.env

