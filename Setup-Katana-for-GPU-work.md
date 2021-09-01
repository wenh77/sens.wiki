### [Here is the PDF version](https://github.com/wenh77/sens/blob/main/Setup%20Katana%20for%20GPU%20work.pdf)  of the instructions below. 

1. You need to first apply for a katana account using the link  https://research.unsw.edu.au/katana or email to ITServiceCentre@unsw.edu.au. Supervisor needs to be copied in order to validate your request. 
2. Once the account is created, You can access the katana cluster. However, if you need to apply for a specific group- for an instance, I have applied to **DBGCSE** group since the group has access to High Performance GPUs, you can contact the katana administrator with this request ( CCing the supervisor ). Please wait till this request to approve
3. Katana has excellent documentation on how to work with it. Please refer this [link](https://unsw-restech.github.io/index.html). 
4. SSH to katana environment and you will be using the login node when you first ssh to katana. 
5.  Install `conda` or `pip` as your package manager and continue with the general package installation procedure.  You can do this while in login node. The packages and user source code can be in login node and are backed up as well.
6. In this example I have created an environment called `pantomine` in `conda`  and already installed the packages
7. You should then start an **[Interactive Job](https://unsw-restech.github.io/using_katana/running_jobs.html#interactive-jobs).** interactive job will allocate the resources and deliver to the head nodes in katana to execute. 
8. Since I require to have  GPUs for my work, the resource allocation code is as follows.

![image-20210901091824150](E:\OneDrive - UNSW\Notes\katana\image-20210901091824150.png)

This will open up a new Interactive session  with 16 CPUs 1 GPUs for 36 Hours. This is depending on your requirements.  This will take some time and the terminal will show the job is ready.

9.   You will have to check whether you have connected to the GPU machine (`ssh k109`). ![image-20210901120327215](E:\OneDrive - UNSW\Notes\katana\image-20210901120327215.png)
10. Typing `nvidia-smi` in the terminal will show the available GPUs in the machine. Please note that this will only be accessible for 36 hours
11. ![image-20210901120529488](E:\OneDrive - UNSW\Notes\katana\image-20210901120529488.png)
12.  Now you can use `ssh/scp` or use an IDE which supports remote code executing to start running you GPU enabled code in katana.