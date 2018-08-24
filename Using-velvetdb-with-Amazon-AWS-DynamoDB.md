Connect URL format:

`velvetdb://dynamodb/<aws-region>[?<param1>=<value1>[&<param2>=<value2>...]]`

Supported parameters:

| Parameter | Meaning |
| ------------- | ------------- |
| awsAccessKeyId  | AWS Access key id  |
| awsSecretKey  | AWS secret key  |
| proxyHost | http proxy host |
| proxyPort| http proxy port  |
| proxyUser | http proxy authorization user name|
| proxyPassword | http proxy authorization password|


Example:

`IVelvetEnviromnent velvetEnv = VelvetFactory.open("velvetdb://dynamodb/us-west-1?awsAccessKeyId=AKIAIOSFODNN7EXAMPLE&awsSecretKey=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY");`