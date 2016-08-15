## Python SSH
Just small SSH connection script to help a lazy person.
Usage:

`import ssh_main
ssh_main.config("tieto.log")
s = ssh_main.SSH("192.168.0.100","pi","raspberry")
s.connect()
s.ex_command("ls")`
