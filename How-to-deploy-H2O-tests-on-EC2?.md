Required configuration:
 - EC2 ssh key
 - EC2 API ID and KEY

1. Connect to an EC2 machine (because transfers inside AWS are much more faster than transfers from office)

2. 

2. To create 5 EC2 instances execute command:
    cd py
    python ec2_cmd create --instance 5

2. ec2_cmd produce file ec2-hosts-r-*.json which contains all information about EC2 _reservation_ (= 5 created machines). It is a regular hosts file which can be used by any hosts test.

3. For example, go to directory testdir_ec2 and run
   python test_cloud_static.py -cj ec2-hosts-r-*.json

4. To terminate machines run:
   python ec2_cmd terminate --hosts ec2-hosts-*.json
