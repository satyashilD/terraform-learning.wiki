
These days having task done in just click is what we all expect, and i tried something like that:

Purpose: Automation of infrastructure operations with Terraform:

We will be trying today configuring EC2 cloud watch alarm with terraform and will try to automate it with Jenkins:

Requirement:
Jenkins Installation:
terraform binary for execution 
Slack if you wish for notifications
and thats all we need for now

Part 1:

We will write a terraform script which looks something like below 
job.tf:

`########### Variable that will accept instance id in runtime ###############
variable "instance" {
  description = "Instance ID"
  type = "string"
}

############### create Cloudwatch alarm ##########################
resource "aws_cloudwatch_metric_alarm" "bat" {
  alarm_name          = "terraform-test"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  evaluation_periods  = "2"
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = "60"
  statistic           = "Average"
  threshold           = "40"

  dimensions = {
      InstanceId = "${var.instance}"
    }
}
`
Now as we have the terraform script ready we now need a executor who will work with jenkins to get this job done and for that we have below shell script:

run.sh:
'
#!/bin/bash

var=$1

terraform init -input=false
terraform plan -input=false    -var 'instance=${var}'  -lock=false
#terraform apply -input=false -var 'instance=${var}' -auto-approve

'
We're done with terraform part here lets move onto jenkins:

Part2:

1.Create a new job on jenkins and in general section click on **This project is parameterized**
give it a name thats it for this field
2. We have to execute terraform so we need to be in the same directory where terraform script is stored so for this click on **Advanced** button in General section and check **Use custom workspace**  then give your directory path in directory field
3. **Add build stpe** from Build section and choose Execute shell command so that we can execute run.sh 
4. Save and Build with Parameter this job now and supply AWS Instance ID as parameter thats all

If you have slack channel then you can add that in postbuild section once you install slack notification plugin 
YOu have to generate token for this from within Slack channel.