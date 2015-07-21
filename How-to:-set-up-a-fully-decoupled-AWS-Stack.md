## 0. Prereqs

**Create a new Stack:**

  - Create a VPC that the Stack will live in. Use [this guide](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/getting-started-create-vpc.html).
    - Note: if you want to use m1.small instance types (i.e. if you're building a staging environment) don't put your subnet in us-east-1e, as apparently you cannot create these previous generation instances there).
  - Create an IAM Role that ElasticSearch will use for "node discovery & custom Cloudwatch metrics". Give this Role AmazonEC2FullAccess and CloudFrontFullAccess policies. Choose a name that indicates that the Role is to be used by the Stack you're setting up.
  - Create a new Stack in OpsWorks. Use the VPC we just set up, Ubuntu 14.04, no ssh key, Default IAM instance profile: the IAM Role we just created.
  - Open Advanced...
  - Chef 11.10
  - Custom cookbook URL: `git@github.com:GovWizely/gw_webservices.git`
  - Ensure the Stack can pull from the repo by adding a Repo ssh key.
  - Berkshelf? yes. Version 3.1.5.
  - Custom JSON: I'll revisit this in the sections that follow.
  - Use OpsWorks security groups: no.

**Stack Users**

Before we start creating instances, make sure you configure which Users you'd like to have ssh/sudo access to instances. You can do this via the Users button in the top right nav.

**Security Groups**

Before we start creating Layers, we need to create the Security Groups that each Layer will assign to its instances. It's easiest to do this all at once. Create two Security Groups:

- "Webservices-Rails": allowing incoming traffic from the internet for SSH, HTTP and HTTPS.
- "Webservices-Elasticsearch": allowing incoming traffic from the internet for SSH, TCP traffic on 9300 from other instancing in this Security Group, and TCP on 9200 from "Webservices-Rails" instances (this will probably change once I've documented adding an internal ELB for the ES cluster).

## 1. Elasticsearch Layer

- Create a Custom Layer called "Elasticsearch".
  - Use "Webservices-Elasticsearch" as its Security Group.
- Add these recipes to the Setup list: java, elasticsearch, elasticsearch::aws, layer-custom::allocation-awareness.

    Note: There are two versions of the ES cookbook. This setup is using the old version (called the 0.3.x branch). The new version became the default midway through the development of this Stack, and is still going through active development. Since it's very new, I've left switching to it as a future improvement.

- In the Networking section, set the "Public IP addresses" option to yes.
- Add the following to the Stack's Custom JSON:
```
{
  "java": {
    "jdk_version": 8,
    "oracle": {
      "accept_oracle_download_terms": "true"
    },
    "accept_license_agreement": "true",
    "install_flavor": "oracle"
  },
  "elasticsearch": {
    "version": "1.4.4",
    "plugins": {
      "elasticsearch/elasticsearch-cloud-aws": {
        "version": "2.4.2"
      }
    },
    "cluster": {
      "name": "[CHOOSE A SUITABLE NAME]"
    },
    "gateway": {
      "expected_nodes": 3
    },
    "discovery": {
      "type": "ec2",
      "zen": {
        "minimum_master_nodes": 2,
        "ping": {
          "multicast": {
            "enabled": false
          }
        }
      },
      "ec2": {
        "tag": {
          "opsworks:stack": "[THE NAME OF YOUR STACK]"
        },
        "groups": "Webservices-Elasticsearch"
      }
    },
    "cloud": {
      "aws": {
        "region": "us-east-1"
      }
    },
    "path": {
      "data": "/mnt/elasticsearch-data"
    },
    "custom_config": {
      "cluster.routing.allocation.awareness.attributes": "rack_id"
    }
  }
}
```
Notes on this config:
- I explicitly set the ES version to 1.4.4.
- The elasticsearch-cloud-aws plugin version has to correspond with the ES version. Mappings between plugin and ES versions can be found in the [plugin's documentation](https://github.com/elastic/elasticsearch-cloud-aws). Here we use 2.4.2.
- discovery.zen.ping.multicast must be disabled in AWS.
- The discovery.ec2.tag.opsworks:stack **must** (repeat **must**) be set to the name of the Stack (i.e. the Name field in Stack Settings). Discovery of other nodes won't work unless this is the case.
- The discovery.ec2.groups setting should be set to the name of the Security Group given to Elasticsearch Layer instances.

You can now add instances to the Layer. Once you have three instances online, log into one of them and do `curl localhost:9200`. If you get a 200 response, the cluster is healthy.

**Load Balancer**

It follows from the fact that we have more than one ES node that we'd want to load balance incoming cluster traffic. I haven't set up such a load balancer at this time however. It's worth considering what we do and don't need from such a LB when deciding how to set this up:

The only incoming traffic will be from instances in the Rails Layer of this Stack. So, we don't need to open the LB to the outside word. We can restrict incoming traffic to only instances that have the "AWS-OpsWorks-Rails-Server" Security Group. There's a couple of solutions that therefore come to mind:

- An AWS ELB contained in a VPS and set to be an "internal load balancer".
- An HAProxy Layer, with a Security Group that only allows incoming traffic from the Rails Layer.

It's worth mentioning that when researching LBs for ES, you'll typically find people discussing putting an HTTP server like nginx in front of the cluster, configuring access creds like basic auth, domain names, DNS, SSL, etc. I believe such discussion is for when you want the cluster to be publicly accessible over the internet. In our case, if make sure the firewall is as tight as possible, I don't think we need to slow down access to the cluster with all those things.

## 2. ElasticCache Instance

[If you're setting up a single instance staging Stack, skip this and instead follow the 

- Create an ElastiCache Cluster, backed by Redis.
- Create an Cache Security Group for the Cluster. Authorize "aws-opsworks-rails-app-server" EC2 Security Groups access. Add this as your Cluster's Security Group.
- The Cluster needs only one Node. Note the Node's Endpoint and Port as we'll need it when setting up the Rails Layer.

## 3. Rails Layer and App

**Rails App Server Layer**

- Create a Rails App Server Layer. The settings I used were as follows:

    ```
    Ruby version: 2.1
    Rails stack: Apache2 and Passenger
    Passenger version: 4.0.46
    RubyGems version: 2.2.2
    Install and manage Bundler: Yes
    Bundler version: 1.5.3
    ```
 
- Add the following recipes to the deploy list: gw_webservices::rails_config, gw_webservices::cors.
- In the Networking section, set the "Public IP addresses" option to yes.
- Add this JSON to the Stack's Custom JSON:
```
{
  "deploy": {
    "webservices": {
      "config": {
        "secret_token": "???",
        "devise_secrets": {
          "secret_key": "???",
          "pepper": "???"
        },
        "sidekiq": {
          "redis_url": "URL OF YOUR ELASTICACHE NODE"
        },
        "environmental_solution": {
          "username": "???",
          "password": "???",
          "web_auth": "???"
        },
        "elasticsearch": {
          "url": "http://PRIVATE-DNS-OF-ONE-OF-THE-NODES:9200"
        }
      },
      "symlink_before_migrate": {
        "config/elasticsearch.yml": "config/elasticsearch.yml",
        "config/initializers/secret_token.rb": "config/initializers/secret_token.rb",
        "config/initializers/devise_secrets.rb": "config/initializers/devise_secrets.rb",
        "config/initializers/sidekiq.rb": "config/initializers/sidekiq.rb",
        "config/initializers/environmental_solution.rb": "config/initializers/environmental_solution.rb"
      }
    }
  }
}
```

**Single instance staging Stack**

If you want everything to be running on only one instance, then you need to install Redis on the Rails instance, rather than use ElastiCache. In order to do that, add `redis-server` to the list of OS Packages in the Layer's settings. After that, remove the deploy.webservices.config.sidekiq and deploy.webservices.symlink_before_migrate."config/initializers/sidekiq.rb" settings from the Stack's Custom JSON. In the absence of Sidekiq settings Sidekiq will talk to localhost:9200.

**Rails App**

- Go to "Apps" and "Add an App". The settings are relatively straight-forward.

Add some instances to the Layer and you're good to go.

Note that we'll revisit the Rails App Server Layer later when setting up a public facing load balancer.

## 4. Sidekiq Layer

You may have noticed in the last section some config related to Sidekiq. At this stage, the Rails app knows how to queue Sidekiq jobs, as it knows how to talk to Redis (i.e. the ElastiCache instance). Now we need to set up the instance which will execute Sidekiq jobs.

Our approach is as follows: we create a Custom Layer called "Sidekiq", add some recipes that will start sidekiq on deploy etc., then rather than add a new instance to the layer, we just add one of the existing Rails instances (which handily already has the Rails app code necessary for the sidekiq runner).

- Create a Custom Layer called "Sidekiq".
- Add the following recipes to the deploy list: gw_webservices::crontabs, sidekiq::deploy gw_webservices::notify_third_parties, gw_webservices::adjust_elasticsearch_indices.

    Note that in addition to installing sidekiq, these recipes install our cronjobs which import documents into our indices. They also do post deploy stuff, like inform Airbrake and New Relic that a deployment happened and adjust our indices based on new code that went out (create new indices, import data into empty indices, etc.).

- Add an instance, but rather than create a new one, choose one of the existing Rails instances.
- Add the following to the Stack Custom JSON (as per instructions in the [opsworks-sidekiq](https://github.com/brainyatom/opsworks-sidekiq) cookbook documentation:
```
{
  "deploy": {
    "webservices": {
      "sidekiq": {
        "start_command": "bundle exec sidekiq -e staging 2>&1 >> log/sidekiq.log"
      }
    }
  }
}
```
- You'll have to redeploy to the instance in order to get the additional Sidekiq stuff on there.

## Rails Layer Revisited: ELB

-- 
## Gotchas / Concerns

- We're not using a VPC. Should we be?
- ES service doesn’t start when instance is stopped then started. Why? [this](https://github.com/elastic/cookbook-elasticsearch/issues/312). Solution? Switch to the new cookbook.
- If **all** ES instances are stopped, when brought back online all indices have been deleted. Why? [I think] due to the way that the ES recipe sets up the machine on start. It does a fresh install, including wiping out the ES data dir. Solution: don’t ever stop all instances in the cluster. Make sure user data is backed up regularly.