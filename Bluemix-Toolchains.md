Used to support Continuous Delivery models within Bluemix. Find out more information at [Toolchains](https://console.ng.bluemix.net/devops/toolchains)

## Setup

There are many ways to get started, follow any of the desired approaches at [working with toolchains](https://console.stage1.bluemix.net/docs/services/ContinuousDelivery/toolchains_working.html)

To start from scratch, make sure to pick "Build your own toolchain" from the Services -> Devops -> Toolchain and name it whatever you want.

### Github

1. Start by adding a new tool integration for Github
1. When prompted, authorize Bluemix Toolchain integration to access your Github account
1. Select "Existing" for the repo type
1. Type in the URL to your git repo and click "Create"

Now you should have issue tracking/code push event triggers for the next step

### Delivery Pipeline

There is extensive documentation on how to set this up at [Delivery Pipeline](https://console.ng.bluemix.net/docs/services/ContinuousDelivery/pipeline_build_deploy.html#deliverypipeline_build_deploy)

#### Build Stage

1. Create a new pipeline by selecting the "Delivery Pipeline" integration from the "Create a tool"
1. Click on the newly created pipeline
1. Click on "Add a Stage"
1. Name this stage "Build" and make the input type "Git Repository" so that you can select your repository from the following dropdowns. It is recommended that you select a github-protected branch for the build event to trigger - by default pick "master"
1. Pick "Run job whenever change is pushed to Git" to enable push events to trigger your delivery pipeline
1. Select the "Jobs" tab at the top and add a new job of type "Build"
1. Pick the appropriate build script for your code - for Node.js apps, pick "npm" and modify the script to run tests and write out a [manifest file](https://docs.cloudfoundry.org/devguide/deploy-apps/manifest.html):
   ```bash
   #!/bin/bash
   export PATH=/opt/IBM/node-v6.7.0/bin:$PATH
   npm install
   npm test
   
   # write out manifest.yml
   echo "Writing manifest.yml..."

   cat > ./manifest.yml <<EOL
   name: ${CF_APP}
   instances: ${CF_INSTANCES}
   memory: ${CF_MEMORY}
   command: npm start
   no-route: true
   services:
     - ${SERVICE_NAME}

   EOL
   ```
1. Leave the "Run Conditions" checked for "Stop running this stage if job fails" - we don't want to continue if the tests do not pass
1. Click on the "Environment Properties" tab at the top and add any environment properties needed to run your tests plus the following:
    - `SERVICE_NAME` - name of any service instance to be used (can have more if you have a bunch of services bound)
    - `CF_APP` - name of the cloud foundry app you want to deploy
    - `CF_INSTANCES` - number of instances you want to start your app with (next step will handle scaling up)
    - `CF_MEMORY` - amount of memory you wish to allocate per instance, like `512M` or `1.5G`
1. Click Save to save your "Build Stage"

#### Deploy Stage

There is a ton of documentation on setting up an "active deployment" or zero-downtime deployment strategy at [active deployment](https://console.ng.bluemix.net/docs/services/ActiveDeploy/updatingapps.html#adpipeline).

1. Create a new Stage -> Deploy and call it "Deploy"
1. On the "Input" tab, select "Build Artifacts" and select the build stage you created in the previous section
1. Make sure the stage trigger is "Run jobs when the previous stage is completed"
1. Click on the "Jobs" tab and add your first job of type "Deploy" and call it "CF Deploy"
   1. Pick deployer type = "Cloud Foundry"
   1. Pick the appropriate target, org, and space
   1. Choose the name of your app, this will be set as the `CF_APP` environment variable in the script
   1. Deploy script should read:
      ```bash
      #!/bin/bash
      export NAME="${CF_APP}_${BUILD_NUMBER}"
      cf push "${NAME}"
      ```
   1. Make sure the "Stop running this stage if this job fails" is checked
1. Add another job of type "Deploy" and call it "Deploy Begin"
   1. Select "Active Deploy Begin"
   1. Make sure target, org, and space are all the same as the previous "CF Deploy" job
   1. Set the rampup and rampdown time to the amount of time it takes your app to boot, like `1m`
   1. Select deployment method "Red Black"
   1. Leave the deployment script as-is
1. Add another job of type "Test" and call it "Test", during this job you will validate that your new app is responding properly
   1. Select "Test Type" as "Simple
   1. Use the following test code:
      ```bash
      #!/bin/bash
      export TEST_RESULT_FOR_AD=1

      ENDPOINT="https://${ROUTE_HOSTNAME}.${ROUTE_DOMAIN}/api/query"

      echo "Testing endpoint: ${ENDPOINT} with POST"

      HTTP_RESPONSE=$(curl -k -I -X POST -sL "${ENDPOINT}")

      echo "$HTTP_RESPONSE"

      HTTP_STATUS=$(echo "$HTTP_RESPONSE" | head -n 1| cut -d $' ' -f2)

      if [ "$HTTP_STATUS" = "200" ]; then
        export TEST_RESULT_FOR_AD=0
      fi
      ```
   1. Make sure to un-check the "Stop running this stage if this job fails" because we need to rollback the app in the next job if it the test fails
1. Add one final job of type "Deploy" called "Deploy Finish"
   1. Select "Active Deploy - Complete"
   1. Make sure target, org, and space are the same as the previous 2 jobs
   1. Leave the build script as-is
1. Select the "Environment Properties" tab at the top and put in the following:
   - `NAME` - leave this blank as it will be exported from the "CF Deploy" job
   - `TEST_RESULT_FOR_AD` - leave this blank as it will be exported from the "Test" job
   - `ROUTE_HOSTNAME` - the route you wish to do Red-Black deployment with. if no application with the same name pattern as your application is specified, nothing special happens with this deploy. otherwise it will use the rampup and rampdown time with this specified route to switch the traffic
   - `ROUTE_DOMAIN` - should just be `mybluemix.net` unless you are on a different domain (like `stage1.mybluemix.net`)

## Try it out

Once you save everything, you should be able to manually trigger the "Build" stage or publish a push event on the linked github repo branch that was specified in the "Build Stage". The benefits of this approach is that it removes all the deployment woes and provides a nice zero-downtime approach to releasing code.