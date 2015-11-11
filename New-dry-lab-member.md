# New dry lab member
Welcome to the dry lab intelligent and beautiful button pusher!

Please perform the following steps:

1. Get an account on saba: http://hpc.mskcc.org/index.php/contact/
2. Add this line to your `~/.bashrc`:
    
    ```
    source /home/debruiji/.bashrc_limr
    ```
    You probably want to add it add the top so it doesn't override your own bashrc aliases etc.
3. Set up your [SSH key](https://help.github.com/articles/generating-ssh-keys/) on saba.
4. Create an account on [Bitbucket](https://bitbucket.org) and ask to be added to the jrflab team. Add the SSH public key you generated on saba to your account.
5. Create an account on [Github](https://github.com/). Add your public ssh key(s).
6. Get on our [Slack channel](https://jrflab.slack.com/) to chat
7. The pipeline determines whether each generated file is the same across all the nodes in the cluster after every completed task. This is to prevent prevent inconsistencies among the nodes. The distributed file system should do that, but it is not thorough enough. It is therefore necessary that the pipeline can access all the nodes in the cluster without a password. Make sure that you can ssh to nodes e01-e06 from saba2 using your SSH key. If a password is asked each time you ssh, please run:
    
    ```
    eval `ssh-agent`
    ssh-add
    ```
    every time before running the pipeline to allow passwordless ssh login.

7 (alternate, easier, lazy version). Generate a ssh key on saba2 using `ssh-keygen` without a passkey, and add your public key to the authorized list using ```cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys```.  Finally, ssh to nodes `e01` to `e06` and ensure password-less `ssh` is working.


