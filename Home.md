## Python SSH
Just small SSH connection script to help a lazy person.
Example usage:
```import ssh_main`
`a = ssh_main.SSH("192.168.0.100", "pi", "raspberry")`
a.connect()
a.ex_command("./test.py")
