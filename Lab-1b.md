Lab 1B Exploring Linux

I practised managing Apache, changing permissions and ownership, and searching for files and text in my local Ubuntu VM. I used the account jay and the folder ~/isea-labs/lab1b. The screenshots below record the commands and results.

Managing Apache

I started Apache and checked its status using these commands:

sudo systemctl start apache2

systemctl status apache2 --no-pager

The output showed active (running) and enabled. The running state describes the current service; enabled refers to its startup configuration.

<img width="632" height="420" alt="image" src="https://github.com/user-attachments/assets/e2b7e7b5-b9d2-4ba2-bb34-73c6c2f4a26d" />


Figure 1. Apache started successfully and its status showed active (running).


Lab 1B  |  

Checking the local website

I opened http://localhost in the Ubuntu browser. The Apache default page confirmed that the local web server responded.
<img width="656" height="437" alt="image" src="https://github.com/user-attachments/assets/8aa7f911-4377-487e-8b91-a8aa591bdedd" />



Figure 2. The Apache default page is visible at http://localhost.

Checking the service status and the browser gave me two ways to verify the result. A running process alone does not confirm that a website responds. This browser check tested the server locally; it did not establish access from another machine.

Further service testing

My screenshots show Apache starting and running. A useful next step is a controlled stop-and-start test on the local VM, checking the state after each command and recording the results. That stop test is not demonstrated by the screenshots here.


Lab 1B  |  

Permissions and ownership

I created permissions.txt and used ls -l to inspect it. I changed its mode to 640, changed the owner and group to root:root, then restored them to jay:jay.

chmod 640 permissions.txt

sudo chown root:root permissions.txt

sudo chown jay:jay permissions.txt

<img width="624" height="364" alt="image" src="https://github.com/user-attachments/assets/82e5f0ae-a2e1-4061-bd4f-d12f1782a7dc" />


Figure 3. The final listing shows jay as owner and group, with mode 640.

Mode 640 gives the owner read/write access, the group read access and other users no access through these mode bits. Changing ownership did not grant administrative privileges or change the mode: it remained 640.

Directory permissions

I used chmod 750 permissions-dir and checked the result with ls -ld. The mode changed from 775 to 750: the group lost write access and other users lost all access. The owner kept full access and the group kept read and traverse access.

<img width="624" height="130" alt="image" src="https://github.com/user-attachments/assets/850f80ab-619f-4670-ac14-7ba805a057d7" />


Figure 4. The directory mode changes from drwxrwxr-x to drwxr-x---.

Directory execute permission allows traversal. Access to a file inside it still depends on that file and the directories in its path.


Lab 1B  |  

File searches and reflection

Finding files

find ~/isea-labs -name 'permissions.txt'

find ~/isea-labs -type f -name '*.txt'

The exact-name search found permissions.txt. The wildcard search also found a text file in my earlier lab02 folder.

<img width="624" height="148" alt="image" src="https://github.com/user-attachments/assets/650e0cb3-2303-421c-95c9-ece73806e3d8" />


Figure 5. Exact-name and wildcard searches locate files. The permission-denied message follows an attempted execution of the text file, not a failed read.

Searching contents

grep -rn 'Linux' ~/isea-labs/lab1b

grep -in 'Linux' permissions.txt

grep -rin 'Linux' ~/isea-labs/lab1b

The case-sensitive search returned nothing because the file contained lowercase linux. With -i, the expected line appeared. The -n option adds line numbers and -r searches recursively.

<img width="627" height="98" alt="image" src="https://github.com/user-attachments/assets/89d1d5e6-d341-4c3c-b6af-7721d4f1ffae" />


Figure 6. Case-insensitive grep finds the expected text and shows its line number.

Problems and lessons learned

I initially typed is instead of ls, then used ls -1 instead of ls -l. Correcting the command displayed the permissions and ownership details I needed. Together with the grep issue, this taught me to check spelling, options and capitalisation before assuming a file or service was faulty.

I learned to inspect the result after each change. Least privilege applies to ownership, permission bits and authorised sudo access together. I would assign only the access needed, then test permitted and denied access using a separate ordinary account. That would provide stronger evidence than inspecting permission listings alone.
