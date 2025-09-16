Procedure to Execute OpenVAS
 Step 1: Install OpenVAS / GVM 
On Kali Linux or Debian-based systems: 
sudo apt update 
sudo apt install openvas -y 
Step 2: Set Up OpenVAS 
Once installed, you need to initialize and update the vulnerability database. 
sudo gvm-setup 
This step can take some time. It does: 
 Initializes scanner 
 Downloads vulnerability feeds 
 Creates a GVM admin user and password 
Take note of the username/password shown at the end. 
If using Kali, you might use sudo gvm-check-setup and sudo gvm-feed-update as needed. 
Step 3: Start OpenVAS Services 
sudo gvm-start 
This starts: 
 Greenbone Security Assistant (web UI) 
 OpenVAS scanner 
 Redis and other required services 
You’ll get a message like: 
GVM services are running and listening on: https://127.0.0.1:9392 
Step 4: Access the Web Interface 
Open your browser and go to: 
https://127.0.0.1:9392 
Login with the username/password provided during setup. 
Step 5: Add the Target System (e.g., Metasploitable 2) 
1. Go to: Configuration > Targets 
2. Click “Create Target” 
3. Name: Metasploitable 2 
4. Host: 192.168.56.101 (example) 
5. Set port list (default is fine) 
6. Save the target 
Step 6: Create a New Task 
1. Go to Scans > Tasks 
2. Click “Create Task” 
3. Fill in: 
o Name: Metasploitable 2 Scan 
o Target: Select the one you just created 
o Scan Config: Choose “Full and fast” (or “Full and fast ultimate” for deeper 
scans) 
4. Save the task 
Step 7: Start the Scan 
 Click the play ▶  icon next to your task name to start the scan. 
 Monitor progress under Scans > Tasks 
Step 8: Review the Results 
After the scan completes: 
1. Go to Scans > Reports 
2. Click on the report name to open detailed findings 
3. Vulnerabilities are listed with: 
o CVE IDs 
o CVSS scores 
o Descriptions 
o Remediation advice 


Output:
![WhatsApp Image 2025-04-02 at 14 42 03_056b04fa](https://github.com/user-attachments/assets/ee57349f-48e9-4448-819c-8de6733c0fb2)
![WhatsApp Image 2025-04-02 at 14 42 14_ef490259](https://github.com/user-attachments/assets/4cc1e9a8-8a1d-4c1e-bb4a-e5e654ff0d99)
![WhatsApp Image 2025-04-02 at 14 42 32_259ea5a8](https://github.com/user-attachments/assets/d20d6cd1-d9a2-4eb8-8060-f49f16622506)
![WhatsApp Image 2025-04-02 at 14 42 21_f50d9aa0](https://github.com/user-attachments/assets/fb95892b-5ffd-42e3-9030-c659c3b950fa)
![WhatsApp Image 2025-04-02 at 14 42 39_73b3cf98](https://github.com/user-attachments/assets/e536ef6d-e01b-49b0-916d-69dc6db00bd2)
![WhatsApp Image 2025-04-02 at 14 42 52_6e79c367](https://github.com/user-attachments/assets/7943cec2-52d6-4ca0-b57e-fd2f6459d327)




