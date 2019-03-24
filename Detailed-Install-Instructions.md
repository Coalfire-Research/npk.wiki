# NPK Installation

NPK was built to be easy to install, but it still has a lot of moving parts that can take a little effort to get working just right. Here's a full breakdown of all the steps needed to get NPK fully up and running for production workloads.

## Custom URLs

NPK supports using custom URLs for your deployment, which requires you to already have a functional route53 hosted zone. Here's the one used by the project, for reference:

[]

Once this hosted zone is configured, we can populate npk-settings.json as follows:

[]

Note how the hosted zone ID from route 53 is used as the 'route53Zone' value, and the custom URLs under 'dnsNames' are both beneath 'npkproject.io'.

## Initial deployment

Once the config file is populated, running `./deploy.sh` from the `terraform` directory handles the deployment of all the supporting infrastructure. This takes about 20 minutes to complete on average, but you'll receive an email afterward with the link to your deployment, as well as the credentials for the first user.

Note that when changing your password after first login, the password must be at least 12 characters long.

## Subscribe to NVidia AMIs

NVidia publishes AMIs which are pre-built with OCL drivers needed by Hashcat.