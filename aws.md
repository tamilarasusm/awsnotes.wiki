1. Create a new IAM Role for "SQS"
	arn:aws:iam::890756660068:role/SQSMessenger
2. Created a new SQS Queue and assign the role for "send" and "receive" messages.
3. Created a new EC2 instance for "sender"
4. Install the JDK

Ubuntu :>

sudo apt update -y
sudo apt install openjdk-11-jdk-headless -y
java --version
javac --version

5. Modify the "security" of ec2 instance and assign the role (refer#1) to ec2
6. Copy the "sender" application jar to ec2 instance

	Syntax:
	scp -i <path-to-private-key> sender-1.jar ubuntu@<Public-IP-ec2>:/home/ubuntu/
	
	Possible failures:
	1. User "ubuntu" do not have WRITE permissions on folder path /home/ubuntu
	2. The folder path /home/ubuntu/ does not exists !
7. Connect using SSH 
    java -jar sender-1.jar
