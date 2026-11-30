Lab 4A Additional Service MySQL
I added MySQL to my Ubuntu 24.04 Azure VM as the additional server service for Lab 4A. I created a small database of services and tested a local account with read-only access. The account could retrieve the records, while an attempted INSERT was rejected. This gave me evidence that both the service and the access restriction worked.
Installation and service checks
I installed MySQL and enabled the service so it could start automatically with the VM:
sudo apt install -y mysql-server
sudo systemctl enable --now mysql

I then checked the service state, installed version and listening addresses:
systemctl is-active mysql
sudo mysql -e "SELECT VERSION() AS mysql_version;"
sudo ss -lntp | grep mysql

The service returned active, and the version query returned 8.0.46-0ubuntu0.24.04.5. The two TCP listeners were 127.0.0.1:3306 and 127.0.0.1:33060 (Figure 1). Both were bound to the local loopback address. This exercise tested local database access; remote MySQL access was not demonstrated.
<img width="673" height="209" alt="image" src="https://github.com/user-attachments/assets/351614f4-6839-478f-a4ed-841ca6a57273" />
Figure 1. MySQL is active; the version and listener checks show both TCP listeners bound to 127.0.0.1.
These checks answer different questions. A running service does not prove that a database account can read data or that its permissions are correct, so I tested those separately.

Database configuration and access tests
My setup_database.sql file created the isea_lab database and the services table. The table used service_id as its integer primary key, with a required service name and port. I applied the setup using the administrative local connection:
sudo mysql < setup_database.sql
<img width="665" height="112" alt="image" src="https://github.com/user-attachments/assets/180e6b95-8b14-4a4e-b3f9-9583198457e9" />

These rows form a service inventory. Listing Apache here does not mean that Apache was connected to MySQL. The SQL file is for a fresh setup: its unconditional CREATE statements can fail if the database, table or account already exists.
Local authentication and permissions
The script created a local MySQL account and granted only SELECT access to this database:
CREATE USER 'azureuser'@'localhost' IDENTIFIED WITH auth_socket;
GRANT SELECT ON isea_lab.* TO 'azureuser'@'localhost';

auth_socket checks the operating-system identity of the local socket connection. It does not allow anonymous or remote passwordless access. I ran the following tests as Linux user azureuser, without sudo, so the results reflected the restricted account:
mysql -u azureuser -e "SELECT CURRENT_USER();
SELECT * FROM isea_lab.services; SHOW GRANTS;"

The output identified azureuser@localhost, returned all three records and showed the SELECT grant. The accompanying USAGE ON *.* line did not grant global data access.
Testing an operation that should fail
mysql -u azureuser -e "INSERT INTO isea_lab.services
VALUES (4, 'Permission test', 9999);"

The result was ERROR 1142 (42000): INSERT command denied. This was the expected outcome: the account could read the inventory but could not add the test row (Figure 2). The error was evidence of the intended restriction, rather than a fault to fix by granting extra privileges.

Evidence and reflection
<img width="669" height="478" alt="image" src="https://github.com/user-attachments/assets/9e8ca2a1-c884-427f-8380-9d4d92145116" />
Figure 2. The local azureuser account reads the inventory and shows its SELECT grant; the attempted INSERT is denied.
Lessons learned and improvements
The main lesson was to test both what an account should be allowed to do and what it should be prevented from doing. A successful SELECT alone would not have shown whether write access was restricted. Checking the account identity and grants also made the result easier to explain.
I also learned that database permissions and Linux administrator access need to be considered together. The MySQL account was read-only, but someone with unrestricted sudo access could still use an administrative connection such as sudo mysql. For a real application, I would separate the application account from the administrator account and limit who can use sudo.
My next improvements would be to test UPDATE and DELETE restrictions, add service monitoring, and create a database backup with a tested restore procedure. These were not completed in this exercise. The Lab 3B backup covered website files and Apache configuration, so it did not protect the MySQL database.
