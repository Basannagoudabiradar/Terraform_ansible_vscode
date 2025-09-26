# Spacelift Terraform + Ansible Project

This repository contains infrastructure automation using Terraform and Ansible.

## Subproject
- [Terraform + Ansible for VPC and Apache EC2 Setup](./terraform-ansible-vpc-ec2-apache/readme.md)



what are the changes and commands to be followed to deploy this project

first generate the ssh key 
To generate an SSH key pair (private and public key), use the following command:


ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa
-------------------------------------------------------------------------------

configure the aws to the aws configure 
AWS Access Key ID : 
AWS Secret Access Key : 
Default region name : 
Default output format : 

-------------------------------------------------------------------------------------------

change the .tfvars file of the particular environment 


aws_region           = "us-east-1"  #in which region should all the infra to be created
vpc_cidr             = "10.0.0.0/16"  #change as ur cidr range is 
subnet_cidr          = "10.0.1.0/24"  #according to the cidr divide the subnet 
availability_zone    = "us-east-1a"   # on which avaliabley zone
ami_value            = "ami.id of that instance and "
instance_type_value  = "instamce typr as per the environment"
key_name             = ".pemkeyname"



Steps to Run Terraform for the all the  Environment
Navigate to the  environment folder which we want to run or deploy in it:

--------------------------------------------------------------------------------------------
cd environments/<which environment >

Initialize Terraform (only once we initial environment):
terraform init

Check the execution plan using the terraform.tfvars file:
terraform plan -var-file="terraform.tfvars"


Apply the infrastructure changes:
terraform apply -var-file="terraform.tfvars"

------------------------------------------------------------------------------------------------------------------------------

Create inventory.ini file:
In the project root, create a file named inventory.ini with the following content:


this one is for the pemkey file

[web]
<ip-of-the-instance> ansible_user=ubuntu ansible_ssh_private_key_file=./terrformansible.pem


this is for the sshkey gen
[web]
<ip-of the instance> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa


Make  apache.yaml playbook 

in root directory apache.yaml
Run the playbook:

ansible-playbook -i inventory.ini apache.yaml


---------------------------------------------------------------------------------------------------


Verify it worked:
Open a browser and go to:

http://<ip-of-the-instance>



-----------------------------------------------------------------------------------------------------------------

based on the environment


to give the permission for the inventroy file 
chmod +x inventory/dynamic_inventory.sh


ANSIBLE_ENV=dev ./inventory/dynamic_inventory.sh --list 

this comand is to list the instance that are deployed in the environment 


this command is to run the ansible palybook 
change the env to run particular environment 


ANSIBLE_ENV=dev ansible-playbook -i inventory/dynamic_inventory.sh playbook.yml

to check wether the ips are correctly dispalyed in jso form 
terraform output -json instance_ips

------------------------------------------------------------------------------------------------------

inventroy file 

ENVIRONMENT=${ANSIBLE_ENV:-prod}
This sets a variable ENVIRONMENT.

It uses the environment variable ANSIBLE_ENV if it exists, otherwise defaults to prod.

Syntax ${VAR:-default} means “use VAR, or if not set, use default”.
--------------
IPS=$(terraform -chdir="../Environment/$ENVIRONMENT" output -json instance_ips | jq -r 'to_entries | .[].value')
terraform -chdir: Runs Terraform from the environment directory (e.g., ../Environment/prod).

output -json instance_ips: Fetches the Terraform output instance_ips in JSON.

jq -r 'to_entries | .[].value':

to_entries turns the JSON object (map of names to IPs) into a list of entries.

.[].value extracts only the IPs.

-r prints raw strings (no quotes).

-------------------------------------------------------------------------------------------------------------------

{
  "all": {
    "hosts": [
$(echo "$IPS" | sed 's/^/      "/;s/$/"/' | paste -sd, -)
    ],
    "vars": {
      "ansible_user": "ubuntu",
      "ansible_ssh_private_key_file": "${HOME}/.ssh/${ENVIRONMENT}-my-key"
    }
  }
}
EOF
🧱 This entire block generates dynamic JSON output for Ansible inventory.

cat <<EOF ... EOF: Here Document (heredoc) syntax to print multi-line text.


bash
Copy
Edit
cat <<EOF
{
  "all": {
    "hosts": [
$(echo "$IPS" | sed 's/^/      "/;s/$/"/' | paste -sd, -)
    ],
    "vars": {
      "ansible_user": "ubuntu",
      "ansible_ssh_private_key_file": "${HOME}/.ssh/${ENVIRONMENT}-my-key"
    }
  }
}
EOF
🧱 This entire block generates dynamic JSON output for Ansible inventory.

cat <<EOF ... EOF: Here Document (heredoc) syntax to print multi-line text.

🧠 Deep Explanation of the Lines Inside:
bash
Copy
Edit
"hosts": [
$(echo "$IPS" | sed 's/^/      "/;s/$/"/' | paste -sd, -)
],
echo "$IPS": Outputs all IPs line by line.

sed 's/^/ "/;s/$/"/':

Adds quotes and indentation to each IP.

Turns 44.199.254.163 → "44.199.254.163"

paste -sd, -: Joins all lines into a single line with commas:

arduino
Copy
Edit
"44.199.254.163", "44.222.84.81", "3.238.146.139"
✔️ This constructs a valid JSON array of hosts.

bash
Copy
Edit
"vars": {
  "ansible_user": "ubuntu",
  "ansible_ssh_private_key_file": "${HOME}/.ssh/${ENVIRONMENT}-my-key"
}
Defines Ansible host variables:

SSH username

SSH private key path (e.g., /home/user/.ssh/prod-my-key)

✅ Why: Ansible needs SSH user and key to connect to EC2 instances.

🟡 Alternatives:

Use Ansible group_vars or host_vars folders.

Use the default SSH config.



-------------------------------+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

this is for not asking yes for every time to go to do ssh to the instance 
this will ask for the permissin for prod env

ansible-playbook -i <(./inventory.sh) add_known_hosts.yml -e "ansible_env=dev"


======================================================================================================

# #!/bin/bash

# ENVIRONMENT=${ANSIBLE_ENV:-prod}

# # Get instance IPs from Terraform output
# IPS=$(terraform -chdir="../Environment/$ENVIRONMENT" output -json instance_ips | jq -r 'to_entries | .[].value')

# # Construct JSON inventory
# cat <<EOF
# {
#   "all": {
#     "hosts": [
# $(echo "$IPS" | sed 's/^/      "/;s/$/"/' | paste -sd, -)
#     ],
#     "vars": {
#       "ansible_user": "ubuntu",
#       "ansible_ssh_private_key_file": "${HOME}/.ssh/${ENVIRONMENT}-my-key"
#     }
#   }
# }
# EOF

# # [web]
# # <ip> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa instance_type=t2.nano
# #  <ip> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa instance_type=t2.micro

# #!/bin/bash

# ENVIRONMENT=${ANSIBLE_ENV:-prod}

# # Get only NEW instance IPs from Terraform output
# IPS=$(terraform -chdir="../Environment/$ENVIRONMENT" output -json new_instance_ips | jq -r 'to_entries | .[].value')

# # Construct JSON inventory (only new hosts)
# cat <<EOF
# {
#   "all": {
#     "hosts": [
# $(echo "$IPS" | sed 's/^/      "/;s/$/"/' | paste -sd, -)
#     ],
#     "vars": {
#       "ansible_user": "ubuntu",
#       "ansible_ssh_private_key_file": "${HOME}/.ssh/${ENVIRONMENT}-my-key"
#     }
#   }
# }
# EOF


