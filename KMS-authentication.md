You can add additional security to certonid by using KMSAuth integration.

Initially you need to create new AWS KMS key (it is good practice to not use the same key, as used for passphrase and/or CA private key encryption). After this you need to modify `certonid.yml` config for serverless and add section about KMSAuth:

```yml
...

kmsauth:
  key_id: arn:aws:kms:<new_kms_key_id>
  service_id: <name_for_service>
  region: <kms_key_region>
  max_valid_until: 24h

...
```

Also you need modify role for AWS lambda and allow to use new KMS key:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "kms:GenerateRandom",
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Sid": "AllowKMSDecryption",
            "Effect": "Allow",
            "Action": [
                "kms:Decrypt",
                "kms:DescribeKey"
            ],
            "Resource": [
                "arn:aws:<kms-key-for-ca-id>",
                "arn:aws:<kms-key-for-kmsauth-id>"
            ]
        }
    ]
}
```

After this AWS lambda function will stop to accept requests, until sign request will not provide kmsauth token. To resolve this problem you need modify `.certonid.yml` config for CLI. Your AWS access should have policy, which allow to create kmsauth token by certain condition:

```json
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
          "arn:aws:<aws_lambda_id>"
      ]
    },
    {
      "Sid": "",
      "Effect": "Allow",
      "Action": [
          "iam:GetUser"
      ],
      "Resource": [
          "arn:aws:iam::<your_aws_account_id>:user/${aws:username}"
      ]
    },
    {
      "Sid": "AllowKMSEncryptIfMFAPresent",
      "Action": [
        "kms:Encrypt"
      ],
      "Effect": "Allow",
      "Resource": [
        "arn:aws:<kms-key-for-kmsauth-id>"
      ],
      "Condition": {
        "StringEquals": {
          "kms:EncryptionContext:to": "<name_for_service>",
          "kms:EncryptionContext:user_type": "user",
          "kms:EncryptionContext:from": "${aws:username}"
        },
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        }
      }
    }
  ]
}
```

After this developer should have to provide valid `username` in certanid config, which should be the same, as AWS IAM user:

```yaml

certificates:
  examplecom:
    public_key_path: ~/.ssh/id_ed25519.pub
    username: <your_aws_username>
    runner: aws
```