# Port-Scanner
This project was developed inside a Kali Linux virtual machine running on VMware Workstation Player. Python's socket module was used to perform TCP port scanning. Git was used for version control, and the source code was hosted on GitHub to enable collaboration, tracking changes, and project documentation through a README file.
# Project Architecture
Windows Host
│
├── VMware Workstation Player
│
└── Kali Linux VM
      │
      ├── port_scanner/
      │      ├── scanner.py
      │      ├── README.md
      │      ├── requirements.txt
      │      └── .gitignore
      │
      └── GitHub Repository
# Step 1: Create Kali Linux VM

Install:
VMware Workstation Player
Kali Linux ISO

Create VM:
Setting	Value
RAM	2–4 GB
CPU	2 Cores
Disk	20 GB
Network	NAT

---Start Kali Linux.

# Step 2: Update Kali

Open Terminal:
sudo apt update
sudo apt upgrade -y

# Step 3: Create Project Directory
mkdir port_scanner
cd port_scanner

Check:
pwd

Example:
/home/kali/port_scanner

# Step 4: Create scanner.py
nano scanner.py

enter the python code 
SAVE::
CTRL + O
Enter
CTRL + X

# Step 5: Test Project

Run:
python3 scanner.py

Example:
Target: 192.168.1.10
Ports: 1-100

Verify output.
