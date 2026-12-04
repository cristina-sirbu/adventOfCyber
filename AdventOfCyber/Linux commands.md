Reveal hidden files => ``ls -la``
Search string in file => ``grep "Failed password" auth.log``
Check where you are in the filepath => ``pwd``
Which user is logged => ``whoami``
Check history of commands ran => ``history``

Scan for open ports => ``nmap -``
Check all ports and what runs behind them => ``nmap -p- --script=banner 10.81.184.119``
With "-sV" option it will also enumerate versions of what is running behind those ports

Get all UDP ports => ``nmap -sU 10.81.184.119``
 Perform advanced DNS queries => ``dig @10.81.184.119 TXT key3.tbfc.local +short``

 Check list open ports from inside the machine => ``ss -tunlp``

Curl POST request => ``curl -X POST -d "username=user&password=user" http://MACHINE_IP/post.php``
If you add -i argument it will also show headers and potential redirects.

Save cookie to file => ``curl -c cookies.txt -d "username=admin&password=admin" http://10.81.177.83/session.php``
Reuse cookie from file => ``curl -b cookies.txt http://10.81.177.83/session.php``

Mention user agent => ``curl -A "internalcomputer" http://10.81.177.83/ua_check.php``
