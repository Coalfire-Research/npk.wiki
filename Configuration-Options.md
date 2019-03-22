# Configuration Options

Here's a breakdown of the configuration options in `npk-settings.json`, and what they all do.
## campaign_data_ttl
`default: 604800`
The lifetime (in seconds) that hash files and campaign results will last before they are deleted automatically.

## campaign_max_price
`default: 50`
The maximum price (in dollars) for a campaign. It's still possible to start campaigns that are estimated to exceed this limit, but they will be terminated when this limit is reached.

## georestrictions
`default: ["US", "CA", "GB", "DE"]`
The whitelisted geographic regions that the UI should be restricted to. Countries are listed in ISO 3166-1-alpha-2 format. If you wish to disable the restriction, you can put an empty array `[]` or remove the setting entirely.

## useCustomDNS
`default: false`
This setting specifies whether you intend to use custom DNS names for your NPK deployment. If set to `true`, you must specify the 'route53Zone' and 'dnsNames' options.

## route53Zone
`default: N/A`
The route53 zone ID to create custom DNS entries in. The route53 zone must exist in the same account as NPK. This setting is required if `useCustomDNS` is set to `true`.

## dnsNames
`default: N/A`
A map of custom URLs to associate with your NPK deployment. The `www` and `api` arrays can only contain DNS names that are valid in the Route53 zone specified above.

## awsProfile
`default: npk`
The name of the AWSCLI Profile you wish to use for deployment. You can test that this is working with `aws --profile <awsProfile> iam get-user`

## criticalEventsSMS
`default: +13035551234`
NPK will deliver critical alerts via SMS to this number. It must include a '+' at the beginning. Critical alerts include any management plane failures or notifications about campaigns exceeding the max price, so it's recommended that you put a valid number here.

## adminEmail
`default: demo@npkproject.io`
The email address for the first user. The invite to NPK will be delivered to this email address after the deployment is complete.