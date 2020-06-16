## Projects
Overlord has build in functionality for project management. From the cli you can manage each project by loading the configuration file with the `load` command. When you deploy the project again, the modifications will be pushed to the providers. For more information visit the [Help](#help).
## Supported Providers
  - Digital Ocean
  - AWS
  - Godaddy
## Variables
The `set` command can be used to initialize the API keys to communicate with the providers. The  domains variable can be used  to add domain names into the overlord project.
```
aws_access_key        aws_secret_key        domains               dotoken               godaddy_access_key    godaddy_secret_key
```
The `./projects/variables.json` can be used to auto load the keys used to authenticate with each of the supported providers and the domain names. When you first set the arguments into your campaign you can save them using the `set variables` command which will create the `variables.json` file. 

# RedBaron
**Red Baron only supports Terraform version 0.11 and will only work on Linux x64 systems. We will try to update it to support newer versions as well on a later phase.** 

For more information on how to modify the terraform modules and about the Red Baron project visit the following [Link](https://github.com/byt3bl33d3r/Red-Baron).

## Notes
### Firewall rules
Overlord does not support adding new firewall rules from the CLI at the current time. You can add or remove rules from the RedBaron modules directory on the Terraform code or after the installation of each provider (i.e. manually via the cloud provider's web interface).
- AWS: https://www.terraform.io/docs/providers/aws/r/security_group.html
- DIGITALOCEAN: https://www.terraform.io/docs/providers/do/r/firewall.html