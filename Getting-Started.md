> You can use [certonid aws terraform module](https://registry.terraform.io/modules/certonid/certonid/aws/latest) to automate setup on AWS Lambda (with several regions), IAM groups and accesses


First you need download and put "certonid" binary in you `$PATH` from [releases page](https://github.com/le0pard/certonid/releases).

Next step to download "serverless.linux.amd64" from [releases page](https://github.com/le0pard/certonid/releases). After this you need generate SSH CA key (**IMPORTANT!** Key should contain passphrase. Certonid not support keys without passphrase):

```bash
ssh-keygen -C CA -f ca
```

Now you can upload public key `ca.pub` to your servers and configure openssh:

```bash
TrustedUserCAKeys /etc/ssh/ca.pub
```

You need create config file `certonid.yml`. Example and configuration explanation you can find on [this page](https://github.com/le0pard/certonid/wiki/Serverless-config).

Next you need encrypt passphrase (and optional SSH CA key) by `symmetric` (this method need `CERTONID_SYMMETRIC_KEY` environment variable with 32 byte random key, `certonid randstr` can generate it) or `aws_kms` method. For this purpose certonid CLI have commands `certonid encrfile` (encrypt file) and `certonid encrstr` (encrypt text). 

Passphrase encryption example:

```
$ certonid randstr
$ CERTONID_SYMMETRIC_KEY="<random_string>" certonid encrstr <ca_passphrase>
# or
$ certonid encrstr -t aws_kms --aws-kms-key-id <aws-kms-key-id> --aws-kms-profile <aws-profile> <ca_passphrase>
```

Put encrypted content for passphrase in `ca.passphrase.content` config.

Optional SSH CA key encryption:

```
$ certonid randstr
$ CERTONID_SYMMETRIC_KEY="<random_string>" certonid encrfile ca
# or
$ certonid encrfile -t aws_kms --aws-kms-key-id <aws-kms-key-id> --aws-kms-profile <aws-profile> ca
```

Now we need pack our files in zip archive:

```bash
$ mv serverless.linux.amd64 serverless # use arm64 binary for graviton chips
$ chmod 777 serverless ca.enc # encrypted SSH CA key
$ zip function.zip serverless ca.enc certonid.yml
```

After this you need upload this function to AWS lambda. AWS Lambda Runtime - Go 1.x. AWS Lambda Handler should be name of a certonid serverless component filename in zip file (in example "serverless"). For `symmetric` encryption you need set the same `CERTONID_SYMMETRIC_KEY` environment variable in AWS lambda, which was used for encryption. For `aws_kms` encryption AWS lambda function should have access to AWS KMS key decrypt functionality. AMI role example:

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
                "arn:aws:<kms-key-id>"
            ]
        }
    ]
}
```

After this you need setup [certonid CLI](https://github.com/le0pard/certonid/wiki/Certonid-CLI-config) to call this AWS Lambda function.