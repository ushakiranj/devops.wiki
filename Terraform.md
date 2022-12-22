terraform init

terraform plan
terraform plan -target=<module.compute_vm>

terraform apply 
terraform apply -target=<module.compute_vm>

To list all the resources in our state file:
terraform state list