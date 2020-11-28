Certonid CLI config use to provide information how to communicate with serverless component. Default config should be located in `$HOME/.certonid.yml` or in current directory, where launched CLI. You can override search config location by `-c/--config` cli argument.

Example:

```yml
cache_path: ~/.certonid_cache

certificates:
  examplecom:
    public_key_path: ~/.ssh/id_ed25519.pub
    username: leopard
    runner: aws
    valid_until: 4h
    aws:
      profile: aws-profile
      region: us-east-1
      function_name: CertonidFunction
    failover:
    - region: eu-central-1
    - region: eu-west-2
      function_name: BackupCertonidFunction
    
  secondcom:
    public_key_path: ~/.ssh/id_rsa.pub
    username: leopard
    runner: aws
    valid_until: 24h
    aws:
      profile: another-profile
      region: us-west-1
      function_name: SecondCAFunction
      kmsauth:
        key_id: arn:aws:kms:key-id
        service_id: some-service
        valid_until: 24h

logging:
  level: info
  format: text
```

Configure Certonid CLI. To trigger AWS Lambda function, AWS Identity and Access Management (IAM) is used. You should create an IAM account for each user that needs to access servers via SSH. Here example for AWS users role:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "",
            "Effect": "Allow",
            "Action": [
                "lambda:InvokeFunction"
            ],
            "Resource": [
                "arn:aws:lambda:<your_aws_labda_function>"
            ]
        }
    ]
}
```

## Configuration

| Key                                              | Default                                               | Variants                                                                   | Description                                                                                            |
|--------------------------------------------------|-------------------------------------------------------|----------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| cache_path                                       | "~/.certonid_cache"                                   |                                                                            | Storage location for certificates, if not provided "certificates.<cert_name>.certificate_path"         |
| certificates.<cert_name>.public_key_path         | It is required, no default value                      |                                                                            | Public key location, which used for certificate sign                                                   |
| certificates.<cert_name>.username                | It is required for user certificate, no default value |                                                                            | Username for user certificate sign                                                                     |
| certificates.<cert_name>.hostnames               | It is required for host certificate, no default value |                                                                            | Hostnames used for host certificate sign (comma separated)                                             |
| certificates.<cert_name>.runner                  | aws                                                   | aws, gcloud                                                                | Serverless runner                                                                                      |
| certificates.<cert_name>.valid_until             | 30m                                                   | valid [golang duration format](https://golang.org/pkg/time/#ParseDuration) | TTL for signed certificate                                                                             |
| certificates.<cert_name>.aws.profile             | No default value                                      |                                                                            | AWS Profile to authorize with aws (if "certificates.<cert_name>.runner=aws")                           |
| certificates.<cert_name>.aws.region              | No default value                                      |                                                                            | AWS Region (if "certificates.<cert_name>.runner=aws")                                                  |
| certificates.<cert_name>.aws.function_name       | No default value                                      |                                                                            | AWS Lambda function name with certonid serverless component (if "certificates.<cert_name>.runner=aws") |
| certificates.<cert_name>.aws.kmsauth.key_id      | No default value                                      |                                                                            | AWS KMS key ID for KMS Auth check (if "certificates.<cert_name>.runner=aws")                           |
| certificates.<cert_name>.aws.kmsauth.service_id  | No default value                                      |                                                                            | KMS Auth service ID for encryption context (if "certificates.<cert_name>.runner=aws")                  |
| certificates.<cert_name>.aws.kmsauth.valid_until | No default value                                      |                                                                            | KMS Auth TTL time for auth (if "certificates.<cert_name>.runner=aws")                                  |
| logging.level                                    | info                                                  | panic, fatal, error, warning, info, debug, trace                           | Logging level for serverless component                                                                 |
| logging.format                                   | text                                                  | json, text                                                                 | Logs format. Awailable "json" or "text"                                                                |
