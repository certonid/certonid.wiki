Serverless config use to provide information for serverless component, like where to find SSH CA key, is this key encrypted or not, settings for signed certificates. Default config should be located in this same folder as serverless component with filename `certonid.yml`. You can override search config location by `CERTONID_CONFIG` environment variable.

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
```

## Configuration

Configuration params:

| Key        | Default                          | Variants            | Description                                                                                        |
|------------|----------------------------------|---------------------|----------------------------------------------------------------------------------------------------|
| ca.storage | file                             | file, aws_s3 (soon) | Describe what storage used to store SSH CA key                                                     |
| ca.path    | It is required, no default value |                     | Describe what SSH CA key path location (for "ca.storage=file" this will be filepath on filesystem) |