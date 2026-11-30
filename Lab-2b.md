Lab 2B Cloud Services and Bash Scripting
I deployed an Ubuntu server in Azure, connected through SSH and wrote a Bash script to check the server. I tested the script manually, then used cron to confirm that it could run without an interactive terminal.
Provisioning and securing the cloud VM
I used Azure for Students and created isea-ubuntu in the isea-labs resource group. Restrictions affected the regions I initially tried, so I selected Malaysia West. The deployed configuration was:
<img width="674" height="195" alt="image" src="https://github.com/user-attachments/assets/27623200-a6a6-464c-9b07-6c8948c40c04" />
I changed the SSH rule from Any source to my client public IP with a /32 prefix. I also resolved a duplicate priority error by assigning priority 300 to TCP port 22. The screenshot records that corrected rule. Public HTTP and HTTPS access was added later for the website in Lab 3A.
<img width="531" height="215" alt="image" src="https://github.com/user-attachments/assets/d67584ac-1d50-4de6-be1b-281d6e1a3f94" />
Figure 1. The SSH rule uses priority 300, TCP port 22 and a single source address with a /32 prefix.


Figure 1. The SSH rule uses priority 300, TCP port 22 and a single source address with a /32 prefix.
Connecting and checking the environment
From Windows PowerShell, I connected using the downloaded private key. The command below records the connection address used during the lab; the current Azure address must be checked before reusing it.
ssh -i "$env:USERPROFILE\Downloads\isea-ubuntu_key.pem" azureuser@172.197.168.91

<img width="626" height="331" alt="image" src="https://github.com/user-attachments/assets/99e6febd-0b1c-402d-a047-3dc408133bf0" />
Figure 2. The SSH session reaches Ubuntu and displays the azureuser prompt.
This was the cloud server, using azureuser. My local VirtualBox VM used jay, even though both machines had the hostname isea-ubuntu. Checking the username helped me distinguish the two environments before running commands. I updated the cloud operating system before continuing with the scripting exercise.
Provisioning taught me to separate subscription restrictions from operating-system problems. Changing Linux commands would not resolve a region policy restriction. For future deployments, I would check regional availability first and record the final VM, disk and network settings together. Restricting SSH reduces exposure, but I still need to protect the private key and review who can use administrative privileges. The key itself is not included in these lab files.


Figure 2. The SSH session reaches Ubuntu and displays the azureuser prompt.
This was the cloud server, using azureuser. My local VirtualBox VM used jay, even though both machines had the hostname isea-ubuntu. Checking the username helped me distinguish the two environments before running commands. I updated the cloud operating system before continuing with the scripting exercise.
Provisioning taught me to separate subscription restrictions from operating-system problems. Changing Linux commands would not resolve a region policy restriction. For future deployments, I would check regional availability first and record the final VM, disk and network settings together. Restricting SSH reduces exposure, but I still need to protect the private key and review who can use administrative privileges. The key itself is not included in these lab files.
Writing and testing the Bash script
I created server_check.sh in ~/isea-labs/lab2b and ran it with the commands below. The saved source file is included separately so its contents can be read clearly alongside the terminal evidence.
chmod +x server_check.sh
./server_check.sh
<img width="545" height="581" alt="image" src="https://github.com/user-attachments/assets/8c0ce67d-72b2-4da1-9e70-73ffee368e5a" />

Figure 3. The manual run prints the server and user, SSH state, directory information and loop counts 1 to 3.
The script stores the hostname in a variable and uses command substitution for the user and timestamp. An if statement checks SSH, a for loop inspects /etc, /var and /home, and a while loop prints three counts. The output let me verify these parts individually. A future improvement would be clearer failure handling and syntax checking with bash -n before execution.

Scheduling the server check with cron
I used the ordinary user's crontab for a temporary every-minute test. The five stars schedule the task every minute. The command appends standard output to cron_test.log, and 2>&1 sends error output to the same log. I checked the schedule and read the result:
crontab -l
tail -n 20 ~/isea-labs/lab2b/cron_test.log
<img width="614" height="513" alt="image" src="https://github.com/user-attachments/assets/9ea19210-59a4-45d2-a9dd-4ed32506b6c9" />

Figure 4. The user crontab contains the test schedule and the log records the script running under azureuser.
The saved log contains 345 execution records, from 29 November 2026 at 23:19:01 UTC to 30 November at 05:03:01 UTC. This provides evidence of repeated scheduled execution. I learned that a schedule alone is insufficient: the log must also be checked for results and failures.
The latest saved user-crontab screenshot still shows the temporary entry, so its removal is not verified. After testing, I would comment out that line through crontab -e and verify the result with crontab -l to prevent unnecessary log growth. This user crontab is separate from the root backup and update schedules in Lab 3B
