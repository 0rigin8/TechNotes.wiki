Retrieving AWS credentials securely via SAML
https://github.com/moritzheiber/crowbar

1. you need AWS CLI
1. install crowbar
>    brew install moritzheiber/tap/crowbar
1. set a profile
> $ crowbar profiles add <profile-name> -u <my-username> -p <idp> --url <idp-app-url>

`Usage:`
`> env AWS_PROFILE=<profile-name> aws s3 ls`

`or `

`export AWS_PROFILE`
`> $ AWS_PROFILE=<profile-name> `
`> aws ec2 describe-instances`
`> terraform plan|apply|destroy`

