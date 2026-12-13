# César N'guessan Nignan

**Cloud Infrastructure & DevOps**  
Brazzaville, Republic of the Congo · UTC+1

I build cloud environments with infrastructure as code and test how they behave when something fails. My work focuses on network design, deployment automation, access control, monitoring, and recovery. I document what I built, why I made those choices, and how I verified that it worked.

## Selected projects

### [CloudNest](https://github.com/CesarNignan/CloudNest) · Three-tier AWS infrastructure
I built a three-tier AWS lab with nested CloudFormation stacks, private EC2 instances behind an Application Load Balancer, and PostgreSQL on RDS. In testing, the app scaled from one instance to two and back as CPU load changed. I also terminated an app instance and confirmed the replacement could still read the same notes. [View the test results](https://github.com/CesarNignan/CloudNest/blob/main/evidence/results.md).

### [AWS Secure Backup Pipeline](https://github.com/CesarNignan/aws-secure-backup-pipeline) · Linux automation and IAM
I used Bash to automate backups from a private EC2 instance to S3. I verified that the instance role could upload backups but couldn’t delete them.

### [Ceev](https://github.com/CesarNignan/ceev-ai-career) · Serverless application
I co-built a serverless AWS app that parses résumés and helps job seekers tailor them to job descriptions.

## Tools I use

- **Infrastructure and automation:** AWS CloudFormation, AWS CLI, Bash, and Python for Lambda functions.
- **Systems and version control:** Linux, Git, and GitHub.
- **AWS infrastructure and operations:** EC2, VPC, IAM, S3, RDS, CloudWatch, and Systems Manager.

**Next up:** Terraform for provisioning AWS infrastructure.

## Contact

[Connect with me on LinkedIn](https://www.linkedin.com/in/cesarnignan/).
