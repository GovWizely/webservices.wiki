## 0. Prereqs

Create a new Stack:
  - Create an IAM Role that ElasticSearch will use for "node discovery & custom Cloudwatch metrics". Give this Role AmazonEC2FullAccess and CloudFrontFullAccess policies. Choose a name that indicates that the Role is to be used by the Stack you're setting up.
  - Create a key pair (EC2 -> Key Pairs) that will be used to ssh into instances.
  - Create a new Stack in OpsWorks. No VPC, Ubuntu 14.04, ssh key we just created, Default IAM instance profile: the IAM Role we just created.
  - Open Advanced...
  - Chef 11.10
  - Custom cookbook URL: `git@github.com:GovWizely/gw_webservices.git`
  - Ensure the Stack can pull from the repo by adding a Repo ssh key (not to be confused with the key pair above).
  - Berkshelf? yes. Version 3.1.5.
  - Custom JSON: I'll revisit this in the sections that follow.

## 1. Elasticsearch Layer

Security notes:

## 2. ElasticCache Instance

Security notes:

## 3. Rails Layer

## 4. Sidekiq Layer

## Rails Layer Revisited: ELB

-- 
## Gotchas / Concerns

- We're not using a VPC.