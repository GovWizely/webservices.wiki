## 0. Prereqs

**Create a new Stack:**

  - Create an IAM Role that ElasticSearch will use for "node discovery & custom Cloudwatch metrics". Give this Role AmazonEC2FullAccess and CloudFrontFullAccess policies. Choose a name that indicates that the Role is to be used by the Stack you're setting up.
  - ~~Create a key pair (EC2 -> Key Pairs) that will be used to ssh into instances.~~ [Better to only give users ssh access IMO]
  - Create a new Stack in OpsWorks. No VPC, Ubuntu 14.04, ~~ssh key we just created,~~ Default IAM instance profile: the IAM Role we just created.
  - Open Advanced...
  - Chef 11.10
  - Custom cookbook URL: `git@github.com:GovWizely/gw_webservices.git`
  - Ensure the Stack can pull from the repo by adding a Repo ssh key (not to be confused with the key pair above).
  - Berkshelf? yes. Version 3.1.5.
  - Custom JSON: I'll revisit this in the sections that follow.

**Add Users to the Stack:**

Before we start creating instances, make sure you configure which Users you'd like to have ssh/sudo access to instances. You can do this via the Users button in the top right nav.

## 1. Elasticsearch Layer

- Create a Layer called "Elasticsearch".

**Load Balancer**

**Security notes**

EC2 handles communication between instances via Security Groups. For instances running ES, we just need instances in our Rails Layer to be able to communicate via TCP on port 9200. The instances also need to be able to talk to each other on port 9300. Since this Layer is a Custom Layer, OpsWorks assigns all instances the Security Group "AWS-OpsWorks-Custom-Server", which allows this communication and a lot more. It seems that it's not possible to configure OpsWorks to not assign this Security Group, so our ES Layer will be open to incoming communication on all ports from any instance type in our stack (in our AWS account AFAICT, but of course not open to the outside world).

## 2. ElasticCache Instance

- Create an ElastiCache Cluster, backed by Redis.
- Create an Cache Security Group for the Cluster. Authorize "aws-opsworks-rails-app-server" EC2 Security Groups access. Add this as your Cluster's Security Group.
- The Cluster needs only one Node. Note the Node's Endpoint and Port as we'll need it when setting up the Rails Layer.

## 3. Rails Layer

## 4. Sidekiq Layer

## Rails Layer Revisited: ELB

-- 
## Gotchas / Concerns

- We're not using a VPC.