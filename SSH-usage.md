## Usage with ssh config

Example:

```
Match Host example.com exec "certonid gencert examplecom"
    Port 22
    User ubuntu
    IdentityFile  ~/.ssh/id_ed25519
    CertificateFile ~/.projects_certs/examplecom-cert.pub
    IdentitiesOnly yes
    # ForwardAgent yes
    PasswordAuthentication no
```

After this you can just use:

```bash
ssh example.com
```

Certonid will check is certificate still valid. If not - it will sign new certificate before connect to server.

## Usage with ssh agent

You need add cert to ssh agent. To do this, certonid need to know location of your private, because certificate is not usable without it:

```bash
certonid gencert examplecom --add-to-ssh-agent ~/.ssh/id_ed25519
```

Certonid will ask passphrase from you private key, if it present. After this you can check, that certificate added to ssh agent:

```bash
ssh-add -l
```

Next you can just use ssh client with ssh agent:

```bash
sss ubuntu@example.com
```

Or add config for this:

```
Host example.com
    Port 22
    User ubuntu
    ForwardAgent yes
    PasswordAuthentication no
```
