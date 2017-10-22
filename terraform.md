# Terraform Overview:
Terraform can be used for orchestration & environment setup at scale yet only returns an "All Success" or "A Failure" type result.  
This often means failures require deeper inspection and analysis throughout the orchestration process. 

# Terminology:
* Manifest: this is any file with a .tf ending
* resources:  the manifest files contain aws_resource declarations, these are resources.
* configs:  these values are specific to an AWS environment and should not be shared.  This represents Access/Secret keys, VPC-IDs, subnets
 or any other data element which can be considered private.

# Setup - variables.tf
The variables manifest is a template with `xxxx` values in places where specific data is needed. A few of the values that require updating to use
the terraform manifests in this repo are:

* access key
* secret key
* vpc_id
* key name
* subnet_id
* security group id (secgroup_id)


# After configuring
Once configured you are able to leverage terraform to create, setup, & destroy various AWS services.
