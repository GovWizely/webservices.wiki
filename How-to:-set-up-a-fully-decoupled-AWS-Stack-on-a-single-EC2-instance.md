This guide follows [the main setup guide](https://github.com/GovWizely/webservices/wiki/How-to:-set-up-a-fully-decoupled-AWS-Stack), but at each step points out differences that need to be done in order to set up on just a single instance.

## 0. Prereqs

#### Create a new Stack:

Follow the steps given, but don't set up a VPC.

#### Security Groups

Rather than set up all described, just create one SG called "Webservices-SingleInstance, with SSH, HTTP and HTTPS open to the world.

## Elasticsearch, Rails, Sidekiq Layers

In order to control the order in which recipes are applied, it's better to just create one layer and apply everything to it. Since one component of our stack is a Rails server, this single layer needs to be a Rails App Server layer. So for each layer described in the main documentation, follow the steps given but apply them to your one Rails App Server layer.

What follows are single-instance-specific instructions for each layer:

## Elasticsearch Layer

The config settings expected_nodes and minimum_master_nodes should be 1. ec2.groups should be Webservices-SingleInstance.

#### Load Balancer

Skip all this.

## 2. ElasticCache Instance

Skip all this.

## 3. Rails Layer and App

#### Rails App Server Layer

Remove deploy.webservices.config.sidekiq, deploy.webservices.config.elasticsearch, deploy.webservices.symlink_before_migrate."config/elasticsearch.yml" and deploy.webservices.symlink_before_migrate."config/sidekiq.yml" from the Stack Custom JSON.

## 4. Sidekiq Layer

Add `redis-server` as an OS Package to your layer.

## Gotchas

The recipe 