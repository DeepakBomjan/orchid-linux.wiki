Welcome to the orchid-linux wiki!
## Sample Questions
Thank you for pointing that out! Here’s the updated scenario using the correct file location for system logs:

### 1. File and Directory Navigation
1. **Scenario:** You need to organize your work documents within your home directory (`~/`). Start by creating a `documents` directory inside your home directory. Then, create the following directory structure under `~/documents/`:  
   - `reports/weekly/`
   - `reports/monthly/`  
   After creating these directories, navigate to the `weekly` directory.

2. **Scenario:** You have navigated to the directory `~/documents/reports/weekly/`. Move up two levels to return to the `documents` directory.

3. **Scenario:** Inside the `~/documents/reports/weekly/` directory, create a hidden file named `.summary.txt`. Then list all files, including the hidden ones, in this directory.

4. **Scenario:** Create a file named `old_report.txt` inside the `~/documents/reports/` directory. After creating the file, delete it.

5. **Scenario:** Create a file named `notes.txt` in the `~/documents/` directory. After creating the file, move it into the `~/documents/reports/monthly/` directory.


### 2. Text Processing
1. **Scenario:** You want to check for errors in the system logs. Search the file `/var/log/syslog` for the words "error" or "Error" and display the matching lines.

2. **Scenario:** The file `/var/log/syslog` contains numerous records. Display the first 10 lines of this file.

3. **Scenario:** In the `/var/log/syslog` file, count the number of lines, words, and characters.

4. **Scenario:** Extract and display the lines from `/var/log/syslog` that contain the string "authentication" from this file.

5. **Scenario:** You have a file `/var/log/syslog`. Replace all occurrences of the word "fail" with "failure" in this file.


### 3. User, Group, and Permission Management
Certainly! Here’s the updated set of scenarios, now including tasks for switching users and logging in:

### 3. User, Group, and Permission Management

1. **Scenario:** Create a new user named `alice` and a group named `staff`. Add the user `alice` to the `staff` group and the `sudo` group to grant administrative privileges. Verify the existence of the user, group, and their group memberships. Switch to the `alice` user and verify you have sudo privileges by running a command with `sudo`.

2. **Scenario:** A new user named `john` needs to be added to the system. Create this user, add `john` to the `sudo` group to grant administrative privileges, and reset the password for `john`. Switch to the `john` user and verify the user’s new password by logging in. Ensure that the user has been added to the `sudo` group and verify their group membership.

3. **Scenario:** Create a directory named `project` inside `/tmp`. Within this directory, create a file named `report.txt`. Before making any changes, view the initial permissions and ownership of `report.txt`. After creating the file, change the owner of `report.txt` to user `alice` and the group to `staff`. Verify that the ownership and permissions have been updated correctly. Switch to the `alice` user and verify ownership changes.

4. **Scenario:** In the `/tmp/project/` directory, create a file named `deploy.sh`. Before modifying permissions, view the current permissions and ownership of `deploy.sh`. Grant the owner of this file read, write, and execute permissions, while granting read and execute permissions to others. Verify that the permissions have been updated correctly. Switch to a user who is not the owner and check the permissions of `deploy.sh`.

5. **Scenario:** You need to add an existing user `mike` to a group named `developers`. Ensure this change is effective by verifying the user’s group membership. Switch to the `mike` user and confirm their group membership by running a command that shows group details.

6. **Scenario:** A temporary user named `guest` needs to be removed from the system, along with their home directory. Delete this user and ensure that their home directory is also removed. Verify that the user and their directory have been deleted successfully. Attempt to switch to the `guest` user to confirm that the user has been removed.

These scenarios now include switching users and logging in to ensure tasks are completed correctly from different user accounts.

### 4. Networking
1. **Scenario:** Verify the IP address assigned to your system's network interface.

2. **Scenario:** Change the hostname of your system to `server01` using a command.

3. **Scenario:** Display the current routing table to check the network paths configured on your system.

4. **Scenario:** Determine the fully qualified domain name (FQDN) of your system.

### 5. Service Management
1. **Scenario:** You need to start a web service on your system. Start the `nginx` service.

2. **Scenario:** Check the status of the `apache2` service to ensure it's running correctly.

3. **Scenario:** A database service is running on your system, but it needs to be stopped for maintenance. Stop the `mysql` service.

This update ensures the scenario is accurate and aligned with common log file locations in Linux systems.
