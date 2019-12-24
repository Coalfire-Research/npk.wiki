# Using Custom Wordlists/Rules
NPK supports the use of custom wordlists & rules, with an important caveat: switching to your own dictionaries is all-or-nothing. **You'll lose community-hosted dictionaries and rules**

## Configuring the storage destinations
The `terraform-selfhost` directory contains all the artifacts you'll use to host your own wordlists and rules files. To start, copy the npk-selfhost.auto.tfvars.sample file to remove the '.sample' at the end, then edit the file to add your AWS access key and secret access key. Once the file is populated, call `terraform apply`:

```bash
npk/terraform-selfhost$ cp npk-selfhost.auto.tfvars.sample npk-selfhost.auto.tfvars
npk/terraform-selfhost$ vim npk-selfhost.auto.tfvars
npk/terraform-selfhost$ terraform apply
```

This will create the buckets you'll use to store your custom files, and will overwrite the config files in the `terraform` directory telling NPK to use self-hosted locations instead of the community-hosted ones. To complete the transition, execute `deploy.sh` from the `terraform` directory.

```bash
npk/terraform$ ./deploy.sh
npk/terraform$ $(terraform output s3_static_site_sync_command)
```

This will push the changes to your current deployment.

## Adding files
When you first switch to self-hosted storage, you'll have no wordlists or dictionary files to pick from. You'll need to upload new ones in order for them to appear in the order selection UI. This is done using the `upload_npkfile.sh` script. The syntax is as follows:

`upload_npkfile.sh <wordlist|rules> <file> [awscli options...]`

Here are a couple examples of its use, assuming that your AWSCLI profile for NPK is 'npk':

```bash
# Upload a wordlist
npk/terraform-selfhost$ ./upload_npkfile.sh wordlist ~/Downloads/Top-1M.txt --profile npk

# Upload a rules file
npk/terraform-selfhost$ ./upload_npkfile.sh rules ~/Downloads/d3adh0b0.txt --profile npk
```

There are a few rules you should follow when uploading wordlists and rules files:
* Uploaded files must be simple text documents, one entry per line.
* You can't rename the files after they're uploaded (at least, not easily), and the filename minus the extension is what is shown in the UI, so make sure the filename is representative of the file before you upload it. For example, uploading 'd3adh0b0.txt' will create an entry called `d3adh0b0`.