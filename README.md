# Apigee X Terraform Quickstart
This is a simple template for creating Google Cloud Apigee X projects with useful settings using Terraform. This builds upon amazing modules in the repositories [apigee/terraform-modules](https://github.com/apigee/terraform-modules) and [GoogleCloudPlatform/cloud-foundation-fabric](https://github.com/GoogleCloudPlatform/cloud-foundation-fabric).

## Resources created
Here are the resources created by this quickstart.

- A Google Cloud project
  - Some org policies are configured to fit publicly accessable APIs in Apigee X:
    - The policies **compute.requireOsLogin** and **compute.requireShieldedVm** are both set to **false**.
    - The policies **iam.allowedPolicyMemberDomains** and **compute.vmExternalIpAccess** are set to **allow all=true**.
- A free Apigee X evaluation instance is provisioned in a given Google Cloud region (default europe-west1 Belgium) with two environments, **dev** and **prod**.
- The **dev** and **prod** environment groups, a public load balancer, and certificates with **nip.io** are also provisioned.
- A **PSC (Private Service Connect)** attachment is also used to connect the public load balancer to the Apigee X instance.
- If the directory `tf_apigee_integration` is used, then Application Integration is also provisioned in the chosen region.

## Deployment
### Prerequisites
- gcloud CLI
- terraform

### Apigee simple deployment
```sh
# set your env variables and source them
source env.sh

# Change to the tf_apigee_simple or tf_apigee_integration directory
cd tf-apigee-x

# Run terraform init on the configuration
terraform init

# Apply the terraform configuration for Apigee eval, creating a project and Apigee X instance and two environments (dev and prod)
terraform apply -var "project_id=$PROJECT_ID" -var "billing_id=$BILLING_ID" -var "project_create=false" --var-file=./x-apigee.tfvars

# Destroy project when finished
terraform destroy --var-file=./x-apigee.tfvars
```
