# Welcome to the terraform-learning wiki!

#. **Components of Terraform**:
1. **Configurations:** 
A Terraform configuration is the text file that contains the infrastructure resource definitions.You can write Terraform configurations in either Terraform format (using the .tf extension) or in JSON format (using the .tf.json extension).

2. **Providers:**
 Terraform leverages multiple providers to talk to back-end platforms and services, like AWS, Azure, DigitalOcean, Docker, or OpenStack. In this post, I’m going to focus on using Terraform with AWS.

3. **Resources:** Resources are the basic building blocks of a Terraform configuration. When you define a configuration, you are defining one or more (typically more) resources. Resources are provider-specific, so a resource for the AWS provider is different than a resource for OpenStack. 

4. **Variables:**
To help make configurations more portable and more flexible, Terraform supports the use of variables. By changing the value of the variables, you could potentially re-use a single configuration multiple times (but not across providers, since resources are provider-specific).


1. **Providers:**
There are many providers that terraform supports like aws,azure,vsphere etc
so to make a provider entry we have to use providers identity inside terraform code let me show an example

provider "aws" {
  region = "us-east-2"
  access_key = "XXXXXXXXXXXXXXXX"
  secret_key = "XXXXXXXXXXXXXXXX"
}

2. **Resource:**

Syntax:component  provider_type  name<br>
Eg. `resource "aws_instance" "test-instance"`


**Provisioners:**
When a resource is initially created,provisioners can be executed to initialize that resource.
provisioner "local-exec" {
command = "echo ${self.private_ip} > file.txt"
}

**# Local & Remote provisioners:**

**Local:**

provisioner "local-exec"{
 command = "echo${aws_instance.instance_name.private_ip} >> private_ip.txt"
}

**Remote:**

**I. Inline:**
provisioner "remote-exec"{
 inline = ["touch test.txt"
			"yum update"
			"yum install httpd"
 ]
}

**II. Script:**

provisioner "file" {
    source      = "script.sh"
    destination = "/tmp/script.sh"
  }

  provisioner "remote-exec" {
    inline = [
      "chmod +x /tmp/script.sh",
      "/tmp/script.sh args",
    ]
  }
  
**2.Execution:**

Terraform Execution process is as below:

**I. Plan:**
Before you go for actual action it is best practice to check a plan output which will let you know all changes that terraform will do or expect from given source code

terraform plan


**II. Execute:**
Once you have a good to go plan then we go ahead and start terraform deployment with below command. Now while execution if terraform come across an issue or error then execution will halt instantly and all resource or changes made before error will not be rolled back that you have to do it yourself.

terraform apply

**III. Destroy:**
If you want to roll back all the changes that made with terraform then it is possible with below command.

terraform destroy

**#. Variables and Modules:**

**Variables:**
Instead of specifying values each time we can use variables instead which will also gives luxury of code re-usability and syntax of variable is as below.

"${var.variable_name}"

**Module:**
For code reusability and simplicity use of module is a great move.

modue "module_name"
{ source = "path of module "}
