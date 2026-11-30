Lab 3B Automating Backups and Server Updates
I created and tested maintenance scripts on my Azure Ubuntu VM. The aim was to make website backups and package updates repeatable, record their results, and schedule them through cron. These results were captured on 30 November 2026; the VM used UTC.
Creating and testing the backup
My backup_web.sh script archives /var/www/html and /etc/apache2 into timestamped .tar.gz files under /var/backups/isea. It uses set -euo pipefail for failure checks and umask 077 to restrict newly created files. I installed it as a root-owned script with mode 750, then ran it manually and inspected the log and archive listing.
sudo install -o root -g root -m 750 backup_web.sh \
  /usr/local/sbin/isea-backup.sh
sudo bash -c '/usr/local/sbin/isea-backup.sh >> /var/log/isea-backup.log 2>&1'
sudo tail -n 10 /var/log/isea-backup.log
sudo ls -lh /var/backups/isea
<img width="653" height="302" alt="image" src="https://github.com/user-attachments/assets/3014e27d-e5ec-40f8-8b00-9050814150a3" />

Figure 1. The backup completed at 04:41:48 UTC and produced a root-owned archive of about 38 KiB with mode 600.
The timestamp made each backup identifiable without replacing the previous archive. Appending output with >> preserved earlier log entries, while 2>&1 included errors in the same log. A completion message and an archive were useful initial checks, but I also needed to verify that files could be recovered.
Restricting access to the script matters because cron runs it with root privileges. If another user could alter its contents, the next scheduled execution could run their commands as root. I would check script ownership as well as archive permissions.

Checking a restore without overwriting live files
I created a separate temporary directory and extracted index.html and apache2.conf from the recorded backup. This kept the live website and configuration intact. I then compared each recovered file with its original using cmp.
restore_dir=$(sudo mktemp -d /var/tmp/isea-restore.XXXXXX)
sudo tar -xzf /var/backups/isea/web-20261130T044148Z.tar.gz \
  -C "$restore_dir" var/www/html/index.html etc/apache2/apache2.conf
sudo cmp /var/www/html/index.html \
  "$restore_dir/var/www/html/index.html"
sudo cmp /etc/apache2/apache2.conf \
  "$restore_dir/etc/apache2/apache2.conf"
<img width="656" height="253" alt="image" src="https://github.com/user-attachments/assets/958fe95b-02e3-4982-b23f-5bbcb5fc88e4" />

Figure 2. Both comparison commands succeeded, and the conditional PASS messages confirm that the two recovered files matched their originals.
This test gave me stronger evidence than the archive size alone. It verified the two selected files at that point in time, rather than a complete server recovery. I did not test rebuilding Apache on another VM or recovering a failed operating system.
I would repeat the restore test after changing the backup script or adding important data. Keeping a record of which files were checked would make the recovery evidence easier to review and expose gaps in backup coverage.
Testing the update script
My update_server.sh script refreshes package indexes and installs available upgrades. It runs noninteractively, allows up to 120 seconds for the dpkg lock during the upgrade step, and keeps existing modified dpkg configuration files. It also reports when a manual reboot is required; it does not automatically reboot the VM.
sudo install -o root -g root -m 750 update_server.sh \
  /usr/local/sbin/isea-update.sh
sudo bash -c '/usr/local/sbin/isea-update.sh >> /var/log/isea-update.log 2>&1'
sudo tail -n 20 /var/log/isea-update.log
<img width="653" height="280" alt="image" src="https://github.com/user-attachments/assets/4c65ccef-d127-49ff-b711-ef3faff87289" />
Figure 3. The manual test upgraded rsyslog from 8.2312.0-3ubuntu9.4 to 8.2312.0-3ubuntu9.5 and recorded Update complete.
The exported log records the test from 04:46:02 to 04:46:10 UTC and reports that no services needed restarting. This confirms a successful manual execution. It does not establish that a later weekly scheduled update ran. In a production system, I would also check application behaviour after upgrades and plan recovery if an update introduced a fault.


Scheduling maintenance and reviewing the limits
I temporarily scheduled the root backup job every minute to test automatic execution. Successive log entries and archives confirmed that it ran. The exported log contains eight scheduled backups between 04:48 and 04:55 UTC. I then removed that temporary root entry and retained the daily backup and Sunday update schedules
<img width="631" height="251" alt="image" src="https://github.com/user-attachments/assets/ad5234e1-9fd3-4817-b67b-2cd51170a100" />
Figure 4. Consecutive log entries and timestamped archives demonstrate the temporary automatic backup test.
<img width="670" height="118" alt="image" src="https://github.com/user-attachments/assets/65565cf2-4e56-4453-80b6-4e888f1e0e90" />
<img width="631" height="152" alt="image" src="https://github.com/user-attachments/assets/f93fa833-e39a-4136-aa3a-72d461bf52cc" />
Figure 5. The final root crontab contains the intended schedules and no every-minute backup entry.
The daily and weekly executions had not yet been observed. Root's crontab is also separate from the ordinary-user server-check job in Lab 2B, so removing one does not remove the other. The VM must be running for these cron jobs to execute.
I learned that automation still needs supervision. Logs need review or failure alerts, and a successful backup needs a restore test. These archives remain on the same VM and exclude MySQL data and TLS private keys in /etc/letsencrypt. My next improvements would be an offsite copy, a retention policy and a tested database backup. I would also choose maintenance times around actual user traffic: the current UTC times are morning in Singapore, not overnight.
