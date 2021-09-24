## AWS
 
Limits:
* Budget = ~k for the entire team (team 3)
* Entire group (4 teams) has a cap (1,152) on the number of concurrent vCPUs.
* Pricing calculator: https://calculator.aws/#/createCalculator/EC2 	
   * E.g.  m5 and c5 classes  of EC2 are ~.05/hour, so ~60K compute hours
 

Check out the instructions to use [AWS with NextFlow](AWS-with-NextFlow)

Tutorials (maybe we can cull this?):
* A simple intro provided by UC Davis: [here](https://video.ucdavis.edu/media/Workshop+11A+Making+Use+of+On-Demand+%22Cloud%22+Computers+from+Amazon+Web+Services/1_l9wfn0lj)
* Basic AWS tutorials: [here](https://aws.amazon.com/getting-started/hands-on/?awsf.getting-started-content-type=content-type%23hands-on&?e=gs2020&p=gsrc&getting-started-all.sort-by=item.additionalFields.sortOrder&getting-started-all.sort-order=asc&awsf.getting-started-category=*all&awsf.getting-started-level=*all)
* [Deploying a Kubernetes Application with AWS EKS](https://aws.amazon.com/getting-started/hands-on/deploy-kubernetes-app-amazon-eks/)
* [Run a serverless "Hello, world" with AWS Lambda](https://aws.amazon.com/getting-started/hands-on/run-serverless-code/)
 
AWS Research and Education Public Sector webinars:
* [Jupyter notebooks using AWS SageMaker Studio](https://www.youtube.com/watch?v=J5l7P593beg&ab_channel=AWSPublicSector)
* [moving your storage to AWS](https://www.youtube.com/watch?did=ep_card&trk=ep_card&v=6O57a3wsuvs&feature=youtu.be&ab_channel=AWSPublicSector)
* [Launching an EC2 Instance in an AWS Educate account](https://www.youtube.com/watch?v=B5JvvsTrm-w&list=PLpOPGFYrQ_DsmGilG55JXVcBUBtbilqQM&index=3&ab_channel=AWSPublicSector) (20m)
* [Serverless Jupyter on AWS](https://www.youtube.com/watch?v=-k53AcgVHTI&ab_channel=AWSPublicSector) (60m)

### Basic Commands

```
# copy a file to an s3 bucket
aws s3 cp <file> s3://bucket-name
# fetch a file from an s3 bucket
aws s3 cp s3://bucket-name/<file> ./
```



***

## GCP

Our group currently has no plans to use GCP, but for completeness:
 
Limits similar to AWS
 
[GCP-Codeathon-Resources.pdf](https://github.com/NCBI-Codeathons/psss-team3-hard-annotation/tree/main/codeathon-resources)

[https://training.nih-cfde.org/en/latest/Cloud-Platforms/Introduction-to-GCP/](https://training.nih-cfde.org/en/latest/Cloud-Platforms/Introduction-to-GCP/)

