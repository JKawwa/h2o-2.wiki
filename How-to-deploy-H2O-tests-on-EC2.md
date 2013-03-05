###Required configuration
 - EC2 ssh key (mrjenkins_test.pem - accessible via AWS management of ask @michal)
 - EC2 API ID and KEY (also in AWS management console or ask @michal)
 - access to EC2 machine 

###Steps
1. Connect to an EC2 machine (because transfers inside AWS are much more faster than transfers from office)
For example (be aware of fact that the machine can be changed in the future): 

        ssh -i ~/.ec2/keys/mrjenkins_test.pem ubuntu@ec2-184-73-55-110.compute-1.amazonaws.com

2. Clone fresh version of H2O repository (if there is no existing version)

        mkdir my_h2o_directory; cd my_h2o_directory
        git clone git@github.com:0xdata/h2o.git

2. To create 5 EC2 instances execute command:
    
        cd py
        python ec2_cmd create --instance 5

3. ec2_cmd produce file ec2-hosts-r-*.json which contains all information about EC2 _reservation_ (= 5 created machines). It is a regular hosts file which can be used by any hosts test.

4. Run EC2 test - for example, go to directory testdir_ec2 and run
   
        python test_cloud_static.py -cj ec2-hosts-r-*.json

5. To terminate machines run:

        python ec2_cmd terminate --hosts ec2-hosts-*.json
