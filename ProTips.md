# Cool Tips

# Backups of Cisco Switches
- `show run` and copy all commands that are shown as things that I typed, and then past it into nvim and get new switch and paste commands and thats the backup
- If switch has been running for years, dont reboot it, make sure you have backup plan if RAM is bad. Have saved copy of config, have a spare ready
- Not a chaos monkey: if switch dies, replace hardware, connect to console, restore config. 
- IF you mess up on a switch, dont save, just restart.
- In troubleshooting network issues, dont start with DNS or some fancy theory. First check the IP address, the subnet mask, and the default gateway
- MAC addresses for local delivery and IP addresses for End to End delivery
- IP addressee tell devlices what local neighborhood they are in, and tell routers how to move traffic between thouse neighboords. Routers connect those networks and stop broadcasts from going everywhere.
- /24 is called subnet mask, tells a device which part of the ip address identifies the network and which part identifies the host
