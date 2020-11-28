Serverless config use to provide information for serverless component, like where to find SSH CA key, is this key encrypted or not, settings for certificate sign. Default config should be located in this same folder as serverless component with filename `certonid.yml`. You can override search config location by `CERTONID_CONFIG` environment variable.

Example:

```yml
ca:
  storage: file
  path: ca.pem
  encrypted:
    encryption: aws_kms
    region: us-east-1
  passphrase:
    encryption: aws_kms
    region: us-east-1
    content: AQICAHhBwiHijA5XW9EyanTVga4XbbwEVCmBLSUiWIxrCrxrUwGGt8JapxlfiJljay3FycLOAAAAZjBkBgkqhkiG9w0BBwagVzBVAgEAMFAGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMtZxOyGi2foFM+y9SAgEQgCOY1N4sMr5RIiyQ4/8yloRIAi6vWaK3n/jEdgPfn3bdJjrkNQ==

kmsauth:
  key_id: ''
  service_id: ''
  region: us-east-1
  max_valid_until: 24h

certificates:
  user:
    max_valid_until: 2h
    additional_principals:
      - "ubuntu"
      - "ec2-user"
    critical_options:
      - "source-address 0.0.0.0/0"
    extensions:
    - "permit-X11-forwarding"
    - "permit-agent-forwarding"
    - "permit-port-forwarding"
    - "permit-pty"
    - "permit-user-rc"
  host:
    max_valid_until: 2h
    additional_principals:
      - "example.com"
    critical_options:
      - "source-address 0.0.0.0/0"
    extensions:
      - "permit-X11-forwarding"
      - "permit-agent-forwarding"
      - "permit-port-forwarding"
      - "permit-pty"
      - "permit-user-rc"

logging:
  level: info
  format: text
```

## Configuration

Configuration params:

| Key                                     | Default                                                                                            | Variants                                                                   | Description                                                                          |
|-----------------------------------------|----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| ca.storage                              | file                                                                                               | file, aws_s3 (soon)                                                        | Storage used to store SSH CA key                                                     |
| ca.path                                 | It is required, no default value                                                                   |                                                                            | SSH CA key path location (for "ca.storage=file" this will be filepath on filesystem) |
| ca.encrypted.encryption                 | No default value                                                                                   | symmetric, aws_kms                                                         | SSH CA key encrypted by provided method (using symmetric, AWS KMS key, etc)          |
| ca.encrypted.region                     | No default value                                                                                   |                                                                            | AWS KMS region (for "ca.encrypted.encryption=aws_kms")                               |
| ca.passphrase.encryption                | symmetric                                                                                          | symmetric, aws_kms                                                         | Method used for SSH CA key passphrase encryption                                     |
| ca.passphrase.content                   | It is required, no default value                                                                   |                                                                            | Encrypted passphrase content                                                         |
| ca.passphrase.region                    | No default value                                                                                   |                                                                            | AWS KMS region (for "ca.passphrase.encryption=aws_kms")                              |
| certificates.user.max_valid_until       | 24h                                                                                                | valid [golang duration format](https://golang.org/pkg/time/#ParseDuration) | Max possible TTL for requested user certificate                                      |
| certificates.user.additional_principals | No default value                                                                                   |                                                                            | Additional user certificate principals (allowed ssh login users)                     |
| certificates.user.critical_options      | No default value                                                                                   |                                                                            | User certificate critical options (like "force-command", "source-address")           |
| certificates.user.extensions            | permit-X11-forwarding, permit-agent-forwarding, permit-port-forwarding, permit-pty, permit-user-rc |                                                                            | User certificate extensions                                                          |
| certificates.host.max_valid_until       | 24h                                                                                                | valid [golang duration format](https://golang.org/pkg/time/#ParseDuration) | Max possible TTL for requested host certificate                                      |
| certificates.host.additional_principals | No default value                                                                                   |                                                                            | Additional host certificate principals (allowed ssh login users)                     |
| certificates.host.critical_options      | No default value                                                                                   |                                                                            | Host certificate critical options (like "force-command", "source-address")           |
| certificates.host.extensions            | permit-X11-forwarding, permit-agent-forwarding, permit-port-forwarding, permit-pty, permit-user-rc |                                                                            | Host certificate extensions                                                          |
| certificates.random_seed.source         | urandom                                                                                            | urandom, aws_kms                                                           | Source for random data to generate certificates                                      |
| kmsauth.key_id                          | No default value                                                                                   |                                                                            | AWS KMS key ID for KMS Auth check                                                    |
| kmsauth.service_id                      | No default value                                                                                   |                                                                            | KMS Auth service ID for encryption context                                           |
| kmsauth.region                          | No default value                                                                                   |                                                                            | AWS KMS region                                                                       |
| kmsauth.max_valid_until                 | No default value                                                                                   | valid [golang duration format](https://golang.org/pkg/time/#ParseDuration) | Max possible TTL for requested KMS auth token                                        |
| logging.level                           | info                                                                                               | panic, fatal, error, warning, info, debug, trace                           | Logging level for serverless component                                               |
| logging.format                          | text                                                                                               | json, text                                                                 | Logs format. Awailable "json" or "text"                                              |