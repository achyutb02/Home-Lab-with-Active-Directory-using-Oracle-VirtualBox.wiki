Welcome to the Home-Lab-with-Active-Directory-using-Oracle-VirtualBox wiki!

# Introduction
In this project, I set up a home lab environment to run Active Directory using Oracle VirtualBox. This involved creating two virtual machines: one to act as the domain controller and another as a client machine. The goal was to learn and understand the fundamentals of Active Directory and Windows networking by simulating a network environment.

## Step 1: Install Oracle VirtualBox
1. Download and Install VirtualBox:
 Go to the [VirtualBox website](https://www.virtualbox.org/) and download the appropriate 
 version for your operating system (Windows or macOS).
 Install VirtualBox by following the installation wizard.
2. Download and Install the VirtualBox Extension Pack:
   On the VirtualBox download page, find the Extension Pack and download it.
   Open VirtualBox, go to File > Preferences > Extensions, and add the Extension Pack.

## Step 2: Prepare the ISO Files
1. ### Download Windows 10 ISO:
   Visit the Microsoft website and download the Windows 10 ISO file. Choose the 64-bit version.
   Save the ISO file in a location you can easily remember, such as the Desktop.
2. ### Download Windows Server 2019 ISO:
   Visit the Microsoft website to download the Windows Server 2019 ISO file.
   Choose the 64-bit version and save it in the same location as the Windows 10 ISO file.

![image](https://github.com/user-attachments/assets/483f1ad1-b864-4fe8-aa72-63a21325732f)

### Step 3: Create the Domain Controller Virtual Machine
1. Create a New Virtual Machine:
   * Open VirtualBox and click on New.
   * Name the VM DC (Domain Controller), select Windows 2019 (64-bit) as the type, and 
     click Next.
2. Allocate Resources (based on the resources you have available):
   * Assign 2 GB (2048 MB) of RAM to the VM.
   * Create a new virtual hard disk with the default settings.
3. Configure Network Adapters:
   *  Go to Settings > Network.
   * Adapter 1 should be set to NAT (to connect to the internet).
   * Add a second network adapter and set it to Internal Network (to connect to the 
     virtual network).
## Step 4: Set Up Active Directory
1. Assign IP Addresses:
* Go to Network and Sharing Center > Change adapter settings.
