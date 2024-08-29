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
  * I accessed Network and Sharing Center > Change adapter settings and assigned a static IP address to the internal network adapter (e.g., 192.168.1.1). This step was necessary for the domain controller to have a consistent network address.
Installing Active Directory Domain Services:

In Server Manager, I navigated to Add roles and features and selected Active Directory Domain Services.
After completing the wizard, I promoted the server to a domain controller and created a new domain with the name example.com.
Setting Up DHCP:

I added the DHCP Server role through Server Manager to enable automatic IP address assignment for the client machines on the internal network.
I configured a DHCP scope with a range of IP addresses that the DHCP server would distribute.

## Step 5

Creating Users with PowerShell:

To streamline user creation, I used PowerShell to generate multiple users in Active Directory. I executed the following script:

`for ($i=1; $i -le 1000; $i++) {
  New-ADUser -Name "User$i" -SamAccountName "User$i" -UserPrincipalName "User$i@example.com" -Path "OU=Users,DC=example,DC=com" -AccountPassword (ConvertTo-SecureString "Password1" -AsPlainText -Force) -Enabled $true
}
`

## Step 5: Creating the Client Virtual Machine
Creating a New Virtual Machine for Windows 10:

I followed the same procedure as for the domain controller, naming this VM Client1.
I allocated 2 GB of RAM and created a virtual hard disk with the default settings.
Configuring the Network:

I ensured the network adapter for this VM was set to the internal network to facilitate communication with the domain controller.
Installing Windows 10:

I started the VM, selected the Windows 10 ISO, and completed the installation process.
Joining the Domain:

After installation, I accessed System Properties > Computer Name and joined the domain example.com.
I used one of the domain accounts created earlier to log in and ensure proper domain integration.

## Step 6: Testing and Verification
Logging into Client1 with a Domain Account:

I logged into the Windows 10 client using a domain account to verify that the domain controller was correctly managing user accounts and policies.
Verifying Network Connectivity:

I checked that the client machine had internet access through the domain controller and confirmed that the virtual network was functioning as expected.

## Conclusion
Through this project, I successfully set up a basic home lab environment with Active Directory using Oracle VirtualBox. This setup has provided me with hands-on experience in managing Windows networks and understanding the role of Active Directory. The knowledge gained from this exercise will be valuable for more advanced network configurations and administrative tasks in the future.

