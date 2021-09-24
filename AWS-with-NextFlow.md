We will be using NextFlow so that we can run our programs either on our local machines or on AWS. To use AWS we will need to create a Role, set up a Compute Environment, and then add to your Job Queue.  To allow out NextFlow to work with AWS we need to make changes to the 'nextflow.config' file and create a new file called 'secrets.sh'. The rest of this document will walk you through each of these steps using the [nextflow_skeletons](https://github.com/TravisWheelerLab/nextflow_skeletons) repo.

### Create a Role
1. Sign on to your codeathon AWS account
2. Click on the 'Services' button in the upper right corner. 
3. Under 'Security, Identity, & Compliance' click 'IAM'
4. From the side menu bar, under 'Access Management', select 'Roles'
5. Hit the 'Create Role' button
6. Select 'EC2' under 'Common use cases' and hit 'Next: Permissions'
7. Type 'S3' into the search bar and then select 'AmazonS3FullAccess'
8. Type 'EC2' in the search bar and then select 'AmazonEC2ContainerServiceforEC2Role'. Then press 'Next: Tags'
9. You can use tags to organize your roles and other settings on AWS.  For the key you can put something like 'Project' and for value something like 'nextflow_skeleton' or you can leave it blank. Then press 'Next: Review'
10. Give your new role a name, like 'nextflow_skeleton' or 'test_role' or whatever you want. Then press 'Create role'
11. This should take you back to the main Roles page. If you type your role's name into the search bar it should come up.

### Set up Compute Environment
1. Click again on 'Services' and, under 'Compute', select 'Batch'
2. From the side bar select 'Compute environments' and then press 'Create'
3. In the 'Compute environment configuration' section ensure that you have selected 'Managed' and 'Enable compute environment', provide a Compute environment name similar to the role name, and select the role name you created form the 'Service role' drop down menu. That last one may be under the 'Additional settings: service role, instance role, EC2 key pair' expansion.
<img src="https://user-images.githubusercontent.com/25143308/134733267-3e207564-2626-443d-8bd8-a544dafb8607.png" width="500">

4. In the 'Instance configuration' section select 'Spot'.  Under 'Allowed instance types' ensure that 'Optimal' is selected and under 'Allocation strategy' select 'SPOT_CAPACITY_OPTIMIZED'
<img src="https://user-images.githubusercontent.com/25143308/134734325-73e22ef3-481e-4d0f-82bd-9d4f096ac5dc.png" width="500">

5. Scroll down and press the 'Create compute environment' button
6. The name you used should now be in your list of Compute environments

### Add to Job Queue
1. While still at 'Batch' select 'Job queues' from the side bar, then press 'Create'
2. In the 'Job queue configuration' section name you job something like 'nextflow_skeleton'
3. In the 'Connected compute environments' section pick the compute environment you just created from the drop down list and then press 'Create'. Your job should now be listed in the queue. 




