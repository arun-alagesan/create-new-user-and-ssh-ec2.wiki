This is a documentation repo as a quick look up for adding additional users to a Linux VM in AWS EC2.

Usually the AWS EC2 will have or require a key pair generated at the time of launch in the VM instance.

User of the VM would be defaulted to either ec2user case if the AMI is Amazon Linux Image V2 , ubuntu incase of the AMI is Ubuntu variant and so on. 

The key-pair would be generated and be added to the authorize_keys file in .ssh folder the default user's home directory. This makes the users to ssh to the instances without any hassles.

Now what if there is another person who needs access to the instances.Its easy to share the public key file from key-pair and use logon as the default users.

This will become a overhead and over the period as the number of users increases, there would not be any way or means to find out who made what changes to the system and when it happened.

So its one of the best practices to create respective users for the VM instance and grant them necessary privileges to operate in the VM.

Now use the below instruction to add new user and grant the necessary autherise to login through ssh.

`sudo adduser newuser --no-password`

This will create the user in the system and the same will be available under the \home directory.





