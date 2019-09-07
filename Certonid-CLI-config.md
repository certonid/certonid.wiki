Certonid CLI config use to provide information how to communicate with serverless component. Default config should be located in `$HOME/.certonid.yml` or in current directory, where launched CLI. You can override search config location by `-c/--config` cli argument.

Example:

```yml
cache_path: ~/.projects_certs

certificates:
  example.com:
    public_key_path: ~/.ssh/id_ed25519.pub
    username: leopard
    runner: aws
    valid_until: 4h
    aws:
      profile: aws-profile
      region: us-east-1
      function_name: CertonidFunction
  second.com:
    public_key_path: ~/.ssh/id_rsa.pub
    username: leopard
    runner: aws
    valid_until: 24h
    aws:
      profile: another-profile
      region: us-west-1
      function_name: SecondCAFunction
```

## Configuration

| Key                                        | Default                                               | Variants                                                                   | Description                                                                                            |
|--------------------------------------------|-------------------------------------------------------|----------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| cache_path                                 | No default value                                      |                                                                            | Storage location for certificates, if not provided "certificates.<cert_name>.certificate_path"         |
| certificates.<cert_name>.public_key_path   | It is required, no default value                      |                                                                            | Public key location, which used for certificate sign                                                   |
| certificates.<cert_name>.username          | It is required for user certificate, no default value |                                                                            | Username for user certificate sign                                                                     |
| certificates.<cert_name>.hostnames         | It is required for host certificate, no default value |                                                                            | Hostnames used for host certificate sign (comma separated)                                             |
| certificates.<cert_name>.runner            | aws                                                   | aws, gcloud                                                                | Serverless runner                                                                                      |
| certificates.<cert_name>.valid_until       | 30m                                                   | valid [golang duration format](https://golang.org/pkg/time/#ParseDuration) | TTL for signed certificate                                                                             |
| certificates.<cert_name>.aws.profile       | No default value                                      |                                                                            | AWS Profile to authorize with aws (if "certificates.<cert_name>.runner=aws")                           |
| certificates.<cert_name>.aws.region        | No default value                                      |                                                                            | AWS Region (if "certificates.<cert_name>.runner=aws")                                                  |
| certificates.<cert_name>.aws.function_name | No default value                                      |                                                                            | AWS Lambda function name with certonid serverless component (if "certificates.<cert_name>.runner=aws") |

