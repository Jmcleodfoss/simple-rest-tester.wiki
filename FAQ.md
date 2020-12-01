## How can I tell simple-rest-tester to accept self-signed certificates?
This can be handled using Node's [NODE_EXTRA_CA_CERTS](https://nodejs.org/api/cli.html#cli_node_extra_ca_certs_file) environment variable.
Put the self-signed certificate somewhere simple-rest-tester can read it from and set `NODE_EXTRA_CA_CERTS` to the location of the file.
### Linux
To accept self-signed certificates for single run of simple-rest-tester using bash or similar shells:
```bash
NODE_EXTRA_CA_CERTS=<path-to-cert.pem> simple-rest-tester
```
You may also set this environment variable for the length of the shell session:
```bash
export NODE_EXTRA_CA_CERTS=<path-to-cert.pem>
```
### Windows
Windows doesn't easily support setting an environment variable for a single command, so you will need to set it either in system settings or in command in your current shell session:
```cmd
SET NODE_EXTRA_CA_CERTS=<path-to-cert.pem>