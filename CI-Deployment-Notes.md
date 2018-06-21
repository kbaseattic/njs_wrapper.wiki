Deployment on CI
When deploying, make sure that latest image is built with jenkins for both NJS and its workers
When deploying, ask Devops to build it on upload Worker on the DTN and chicagoawe235

Test against CI by
1) Updating your test.cfg with the correct token and endpoiunt
2) Updating your deploy.cfg with the dev_tools/ci_deployment.deploy file
gradle test --tests CondorIntegrationTest