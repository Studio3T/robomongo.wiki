## Workaround Solution for SSH problems on Linux/macOS

```
// with password
ssh -L 27018:192.168.3.28:27017 user@192.168.3.28
(ssh -L localport:mongodb_ip:port user@ssh_server_ip)

// with private key
ssh -i temp/priv_key.pem -L 27018:192.168.3.48:27017 user@192.168.3.48
(ssh -i /path/to/private_key.pem -L localport:mongodb_ip:port user@ssh_server_ip)
```

Go to Robo 3T, create connection with localhost:27018

(Note: No need to enable SSH on Robomongo, SSH tunnel is handled by terminal.)