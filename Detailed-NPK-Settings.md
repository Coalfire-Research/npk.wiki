# Detailed NPK Settings and Usage
NPK uses a single settings file `npk/terraform/npk-settings.json` in JSON format to specify all the details of your NPK deployment. You can read about each setting, its effects, and its expected values below.

## npk-settings.json.sample
NPK ships with a 'sample' settings file to get you started. Simply copy `npk/terraform/npk-settings.json.sample` to `npk/terraform/npk-settings.json` for a good starting point.

## Settings Details

### backend_bucket
The backend_bucket setting specifies the AWS S3 bucket that will be used to host the Terraform state files for both NPK and NPK-selfhost (when used). Since this defines the name of an AWS S3 bucket, it must be universally unique. Deploy.sh will check whether this bucket exists in your account, and will create it for you if it doesn't exist. This value should never be changed after deployment.

This setting has no functional default value, and must be changed prior to deployment.
**Allowed values** are any allowed AWS S3 bucket name. See more [here](https://docs.aws.amazon.com/AmazonS3/latest/dev/BucketRestrictions.html)

### campaign_data_ttl
This setting specifies the length of time that user-uploaded files and campaign results should persist in S3 before they are automatically deleted.

**Default value:** 604800 **seconds** (7 days)
**Allowed Values:** integer seconds. Values under 3600 will cause issues with campaigns.

### campaign_max_price
This setting specifies the 'hard limit' of cost for any given campaign run by NPK. The campaign builder will allow campaigns in excess of this to be created, but will terminate the instances when the total cost exceeds this value.

**Default value:** 50 **dollars**
**Allowed Values:** integer dollars.

### georestrictions
This setting specifies what geographic regions are permitted to access the NPK UI in a 'whitelist' behavior. Regions not specified here will receive an HTTP '403 Forbidden' error when attempting to access the UI.

**Default value:** ["US", "CA", "GB", "DE"]
**Allowed Values:** Array of strings, each string being an [ISO 3166-1 alpha-2 country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2).

### campaign_max_price
This setting specifies the 'hard limit' of cost for any given campaign run by NPK. The campaign builder will allow campaigns in excess of this to be created, but will terminate the instances when the total cost exceeds this value.

**Default value:** 50 **dollars**
**Allowed Values:** integer dollars.

### campaign_max_price
This setting specifies the 'hard limit' of cost for any given campaign run by NPK. The campaign builder will allow campaigns in excess of this to be created, but will terminate the instances when the total cost exceeds this value.

**Default value:** 50 **dollars**
**Allowed Values:** integer dollars.

