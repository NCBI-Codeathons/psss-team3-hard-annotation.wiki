One convenient way to set up a workflow to work either locally or on AWS is to use a workflow tool like NextFlow.  Let's do that. To use AWS, we'll create a Role, set up a Compute Environment, and then add to your Job Queue.  
To explore the development of a NextFlow script, we'll use our [nextflow skeletons](https://github.com/TravisWheelerLab/nextflow_skeletons) repo.
To allow NextFlow to work with AWS we'll make changes to the 'nextflow.config' file and create a new file called 'secrets.sh'. 


AWS-with-NextFlow

### Create a Role
1. Sign on to your codeathon AWS account.
2. Click on the 'Services' button in the upper right corner. 
3. Under 'Security, Identity, & Compliance' click 'IAM'.
4. From the side menu bar, under 'Access Management', select 'Roles', and then press the 'Create Role' button.
5. Select 'EC2' under 'Common use cases' and hit 'Next: Permissions.
6. Type 'S3' into the search bar and then select 'AmazonS3FullAccess'.
7. Type 'EC2' in the search bar and then select 'AmazonEC2ContainerServiceforEC2Role'. Then press 'Next: Tags'.
8. You can use tags to organize your roles and other settings on AWS.  For the key you can put something like 'Project' and for value something like 'nextflow_skeleton' or you can leave it blank. Then press 'Next: Review'.
9. Give your new role a name, like 'nextflow_skeleton' or 'test_role' or whatever works for you to identify the purpose of this role. Then press 'Create role'.
10. This should take you back to the main Roles page. If you type your role's name into the search bar it should come up.

### Set up Compute Environment
1. Click again on 'Services' and, under 'Compute', select 'Batch'.
2. From the side bar select 'Compute environments' and then press 'Create'.
3. In the 'Compute environment configuration' section ensure that you have selected 'Managed' and 'Enable compute environment', provide a Compute environment name similar to the role name, and select the role name you created form the 'Service role' drop down menu. That last one may be under the 'Additional settings: service role, instance role, EC2 key pair' expansion.
<img src="https://user-images.githubusercontent.com/25143308/134733267-3e207564-2626-443d-8bd8-a544dafb8607.png" width="500">

4. In the 'Instance configuration' section select 'Spot'. Under 'Allowed instance types' ensure that 'Optimal' is selected and under 'Allocation strategy' select 'SPOT_CAPACITY_OPTIMIZED'.
<img src="https://user-images.githubusercontent.com/25143308/134734325-73e22ef3-481e-4d0f-82bd-9d4f096ac5dc.png" width="500">

5. Scroll down and press the 'Create compute environment' button.
6. The name you used should now be in your list of Compute environments.

### Add to Job Queue
1. While still at 'Batch', select 'Job queues' from the side bar, then press 'Create'.
2. In the 'Job queue configuration' section name you job something like 'nextflow_skeleton'.
3. In the 'Connected compute environments' section pick the compute environment you just created from the drop down list and then press 'Create'. Your job should now be listed in the queue. 

### Change nextflow.config
1) If you have not already done so, clone the [nextflow_skeletons](https://github.com/TravisWheelerLab/nextflow_skeletons) repo to your local computer.
2) Open 'nextflow.config' in the 'char_count' directory. 
3) Find the line `process.queue = 'skeleton-char_count-queue'`
4) Replace 'skeleton-char_count-queue' with  the name you gave to your job in AWS. 

### Create secrets.sh
1. In the nextflow_skeletons directory create a file called secrets.sh and copy into it the text below. 
<img src="https://user-images.githubusercontent.com/25143308/134738374-08a74f8b-4ca5-4a9c-aad0-78198522ee32.png" width="300">

2. This list will be updated once we know how to get access keys. 

