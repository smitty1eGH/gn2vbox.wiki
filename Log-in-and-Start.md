# LiveCD prompt
Wait a minute or so for the system to boot, bring up sshd, request and receive an IPv4 address from the DHCP server. The first and only command to execute at the livecd prompt is: `ip addr` to determine what to type into the MobaXterm.
 
![ipaddr](https://github.com/smitty1eGH/gn2vbox/blob/master/images/vbox5.PNG)

Your address will vary; it looks like I get in with `ssh root@192.168.1.231` and the password, which was set at boot time is passwd.
> Now, it goes without saying that `passwd` for root is strictly for instructional purposes only, and must never be so stupidly set on anything that is near customer-facing. Seriously.
Pasting that into MobaXterm, I see:

![moba](https://github.com/smitty1eGH/gn2vbox/blob/master/images/vbox6.PNG) 