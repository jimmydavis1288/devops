Program 6 — Easy Step-by-Step Solution
Aim
Set up Jenkins CI pipeline using Maven and GitHub.
Step 1: Start Jenkins
Open browser:
http://localhost:8080
Login to Jenkins
Step 2: Install Plugins
Go to:
Manage Jenkins → Plugins
Install:
Git Plugin
Maven Integration Plugin
Pipeline Plugin
Restart Jenkins if asked.
Step 3: Create Maven Project
Open CMD:
mkdir program6
cd program6
Create project:
mvn archetype:generate -DgroupId=com.example -DartifactId=myapp 
DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
Go inside project:
cd myapp
Step 4: Build Project
mvn clean package
If successful you will see:
BUILD SUCCESS
Step 5: Push Project to GitHub
Create repository in:
GitHub
Upload ONLY:
pom.xml
src
project files
inside myapp.
Repository root should directly contain:
pom.xml
src
Step 6: Create Jenkins Job
In Jenkins:
New Item
Name:
prog6
Select:
Freestyle project
Click OK.
Step 7: Configure GitHub
Under:
Source Code Management
Select:
Git
Paste GitHub repository URL.
Under Branches to build:
*/main
Step 8: Build Trigger (Optional but 
Recommended)
Tick:
Poll SCM
Schedule:
H/5 * * * *
Step 9: Configure Build
Scroll to Build section.
Click:
Add build step
Select:
Invoke top-level Maven targets
Goals:
clean package
If pom.xml is inside myapp folder:-f myapp/pom.xml clean package
Step 10: Save and Run
Click:
Save
Then:
Build Now
Step 11: Verify Output
Click build number → Console Output.
Expected:
BUILD SUCCESS
Result
Jenkins successfully:
Pulled code from GitHub
Built Maven project
Executed CI pipeline successfully
Program 7 — Easiest Possible Solution
Goal:
Install Ansible
Create inventory
Run one playbook
Show success
That’s all faculty mainly checks.
Step 1: Open PowerShell as Admin
Run:
wsl --install
Restart PC if asked.
Step 2: Install Ubuntu
Open Microsoft Store.
Install:
Ubuntu
Open Ubuntu.
Create username/password.
Step 3: Update Ubuntu
Run:
sudo apt update -y
Step 4: Install Ansible
Run:
sudo apt install ansible -y
Verify:
ansible --version
Step 5: Create Working Folder
mkdir ansible-lab
cd ansible-lab
Step 6: Create Inventory File
nano inventory.ini
Paste:
[local]
localhost ansible_connection=local
Save:
CTRL + O
Enter
CTRL + X
Step 7: Test Ansible
Run:
ansible all -i inventory.ini -m ping
Expected:
pong
Step 8: Create Playbook
nano install_htop.yml
Paste:---- name: Install htop
hosts: local
become: true
tasks:- name: Install htop package
ansible.builtin.package:
name: htop
state: present
Save:
CTRL + O
Enter
CTRL + X
Step 9: Run Playbook
ansible-playbook -i inventory.ini install_htop.yml
Expected:
changed: [localhost]
Step 10: Verify
Run:
htop
If screen opens → success.
Press:
q
to exit.
Done 
✅
Take screenshots of:
ansible --version
pong output
playbook execution
htop running
Goal:
Jenkins builds Maven project
Ansible deploys .jar
Application runs
That’s enough to satisfy the question.
PART A — Jenkins + Maven
Step 1: Use Existing Maven Project
Use the same Maven project from Program 6.
Must contain:
pom.xml
src
Step 2: Push to GitHub
Use your existing GitHub repo.
Example:
https://github.com/yourname/maven_project.git
Step 3: Create Jenkins Job
Open:
http://localhost:8080
Create:
New Item
Freestyle Project
Step 4: Configure GitHub
Under:
Source Code Management
Git
Paste repo URL.
Branch:
*/main
Step 5: Build Trigger
Tick:
Poll SCM
Schedule:
H/5 * * * *
Step 6: Build Step
Add build step:
Invoke top-level Maven targets
Goals:
clean package
If pom.xml inside myapp:-f myapp/pom.xml clean package
Step 7: Save and Build
Click:
Save
Build Now
If console shows:
BUILD SUCCESS
Part A completed.
PART B — Ansible Deployment
Step 8: Open Ubuntu WSL
Open:
Ubuntu
Step 9: Install Ansible
sudo apt update -y
sudo apt install ansible -y
Step 10: Create Ansible Folder
mkdir ansible-lab
cd ansible-lab
Step 11: Create Inventory
nano inventory.ini
Paste:
[local]
localhost ansible_connection=local
Save:
CTRL+O
Enter
CTRL+X
Step 12: Create Playbook
nano deploy.yml
Paste:---- hosts: local
become: true
tasks:- name: Copy jar
copy:
src: /mnt/c/ProgramData/Jenkins/.jenkins/workspace/prog6/target/myapp-1.0
SNAPSHOT.jar
dest: /home/jimmy/ansible-lab/app.jar
mode: '0755'- name: Run jar
shell: nohup java -cp /home/jimmy/ansible-lab/app.jar com.example.App > app.log 2>&1 &
Save:
CTRL+O
Enter
CTRL+X
Step 13: Run Playbook
ansible-playbook -i inventory.ini deploy.yml
If successful:
changed: [localhost]
Step 14: Verify
Run:
cat app.log
If application output appears → completed.
Only Java is missing inside Ubuntu WSL.
Install Java there:
sudo apt install openjdk-17-jdk -y
Verify:
java -version
Then run playbook again:
ansible-playbook -i inventory.ini deploy.yml
Then check:
cat app.log
Using:
java -cp app.jar com.example.App
bypasses the manifest requirement and directly runs the class.
1. Open Azure DevOps
Azure DevOps
Open your project.
2. Go to Pipelines
Pipelines → New Pipeline
3. Select GitHub Repo
Choose:
GitHub
your Maven repo
4. Choose Starter Pipeline
Delete everything.
Paste this:
trigger:- main
pool:
vmImage: ubuntu-latest
steps:- script: mvn package
displayName: 'Build Project'- script: |
mkdir deployed
cp target/*.jar deployed/
echo "Deployment successful"
displayName: 'Simulate Deployment'- script: |
ls deployed
displayName: 'Verify Deployment'
5. Click
Save and Run
6. Done 
✅
If pipeline becomes green:
build success
deployment simulation success
