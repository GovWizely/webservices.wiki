# Plan

### 1. Open source the industry_mapping (IM) app

##### TODO:

1. Compile list of files that have sensitive data which should not be OS’ed.
2. Create new IM repo in GW account, init it with single commit containing all code minus sensitive files (and Capistrano config?)
3. Fork GW repo in ITA account, adjust IM production’s deployment process so that it includes sensitive files (just like how webservices was done).

### 2. Set up AWS Stack for IM staging

##### Notes:

- We’d use staging to test code changes to IM. However, when mapping industries during import on production *and staging*, we should communicate with IM production (so that we are getting production data).

### 3. Make IM production accessible via DNS lookup

Right now in order to access it you must add an entry to the system's /etc/hosts file.

### 4. Use IM in all existing webservices importers

##### TODO:

1. Adjust all importers so that they query IM for industry field values. We'd use the [industry_mapping_client gem](https://github.com/GovWizely/industry_mapping_client).
2. Adjust query params of all endpoints so that they accept an "industries" (plural) param and that they each work in a consistent way.

##### Notes:

- When writing specs, we should use the [VCR gem](https://github.com/vcr/vcr) to record results from IM, so that our specs don’t access the network every time they run.

### 5. Establish a “feedback” process
...that gathers industry strings from new sources and ensures they are added to IM.

One way to do this would be to add functionality to IM that records unfulfilled lookups and provides a tool for admin users to go through these and add them to the DB as necessary.

##### Notes

- If we do go with the "unfulfilled lookups" feature, we'd need to take care to only record if the requests came from specific environments (probably staging and production).

# To Discuss

1. IM production setup. Are we going to keep the current production hosting as-is, or scrap it and manage it under ITA's AWS OpsWorks account? If we're to keep it as-is, I may need ssh access to the server in order to complete Plan 1.3. and Plan 3. above.
2. The [questions that Yury brought up](https://www.pivotaltracker.com/story/show/79335014).
3. We should work out the details of the feedback process mentioned in Plan 5.
    