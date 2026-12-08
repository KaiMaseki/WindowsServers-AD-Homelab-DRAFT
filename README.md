# WINDOWS SERVER 2022 ACTIVE DIRECTORY LAB

This is an Enterprise-level Active Directory lab built in VMware Workstation Pro. Features automated PowerShell user provisioning, multiple Domain Controller replication, strict Group Policy Objects (GPOs) and Network Security, along with a functional system backup and rollback strategy.

## PURPOSE OF THIS LAB

The purpose of this project is to design, configure, and secure a resilient, multi-tier corporate network baseline. This environment bridges theoretical infrastructure design with practical administrative operations. By simulating real-world enterprise lifecycles via raw Virtual Machines (VMs), this repository will demonstrate the following:

- Serve as hands-on proof of concept for modern system administration and help-desk practices.
- Demonstrate the corporate standard.
- Using system architecture to integrate bulk PowerShell automation and user management.
- Achieve a seamless workflow across distinct Organizational Units (OUs) via Powershell and Active Directory (AD).
- Simulate real-world corporate scenarios
- Using Group Policy to centrally enforce security rules and lock down user workstations.
- Creating custom Group Policy settings to restrict risky permissions and secure the network from attackers.
- Maintain infrastructure stability.
- Demonstrate Recovery and Rollback plans.

## PREREQUISITES

### CHOOSING THE VIRTUAL MACHINE SOFTWARE

For this project, there will be two Domain Controllers named `ActiveDirectory-DC01` and `ActiveDirectory-DC02`. I have chosen to go with `VMWare Workstation Pro` since it is a free and powerful VM available for public usage. 

<img width="953" height="482" alt="image" src="https://github.com/user-attachments/assets/45559220-3ff4-4210-9ca8-b6e7063e6654" />

### ADDING A PRIVATE SWITCH TO VMWARE WORKSTATION PRO

For the networking part of the lab, a Private Switch, or `VMnet`, will be added to the hypervisor, due to prevent conflicts of the Home Internet with the VMs.

<details>
  <summary> <h4> Adding a Private Switch on VMWare Workstation Pro </h4>  </summary>
  <br>

  1. Opened the <code> Virtual Network Editor </code> and gave <code> UAC Privileges </code> to change the settings <br> <br> <img width="442" height="385" alt="image" src="https://github.com/user-attachments/assets/878a8a30-1817-4eb7-9588-800e0d0269ed" />
 <br>
  2. Added <code> VMnet2 </code> to the <code> Virtual Network Editor </code> <br> <br> <img width="443" height="386" alt="image" src="https://github.com/user-attachments/assets/85141e7f-6daf-4dcc-85d7-ede54279cfb2" />
 <br>
  3. Verified that <code> Host-only </code> was checked, along with both <code> Connect a host virtual adapter to this network </code> and <code> Use Local DHCP service to distribute IP address to VMs </code> have been checked <br> <br> <img width="443" height="383" alt="image" src="https://github.com/user-attachments/assets/b454fa83-7af3-41a3-9428-f565b33324d3" />
 <br> <br>

  VMnet2 has now being configured as a Private Switch for VMWare Workstation Pro.
</details>

## PHASE ONE - INSTALLING THE DOMAIN CONTROLLER

### SETTING UP ACTIVEDIRECTORY-DC01 ON VMWARE WORKSTATION PRO

Here is the step-by-step installation process as I install `ActiveDirectory-DC01`

<details>
  <summary> <h4> ActiveDirectory-DC01 </h4>  </summary>
  <br>
  1. Create a New Virtual Machine <br> <br> <img width="956" height="491" alt="image" src="https://github.com/user-attachments/assets/0aa60380-4549-4e0d-a1b7-2844b622121f" /> <br>
  2. Chose <code> Typical Installation </code> <br> <br> <img width="322" height="314" alt="image" src="https://github.com/user-attachments/assets/bd3cbdc1-c523-4821-b067-a4dab37aaca2" />
 <br>
  3. Chose <code> I will install the operating system later </code> <br> <br> <img width="326" height="318" alt="image" src="https://github.com/user-attachments/assets/6a531199-9a9d-46f2-961a-e65bf67ae313" />
 <br>
  4. Configured the Guest Operating System to <code> Microsoft Windows </code> and  <code> Windows Server 2022 </code> <br> <br> <img width="319" height="317" alt="image" src="https://github.com/user-attachments/assets/091a48f9-27ba-41c1-a996-42e6f0f98c83" /> <br>
  5. Set the VM name and file location <br> <br> <img width="319" height="311" alt="image" src="https://github.com/user-attachments/assets/283eb739-b6a9-483a-be6b-c55e888a0853" />
  <br>
  6. Allocate <code> 60GB of storage </code> and configure to be as a <code> single file </code>, due to not requiring any moving on this device and to give the best performance <br> <br> <img width="320" height="311" alt="image" src="https://github.com/user-attachments/assets/c04b3d0a-c94b-4345-be2f-820c0df389e8" />
 <br>
  7. Verified information was correct on setup and proceeded to <code> Customize Hardware </code> <br> <br> <img width="313" height="314" alt="image" src="https://github.com/user-attachments/assets/3edefdc3-1525-4ea4-874b-f393a1c4b8a0" />
 <br>
  8. Allocated <code> 4GB of RAM </code> to the VM to ensure smooth, functional operation <br> <br> <img width="558" height="495" alt="image" src="https://github.com/user-attachments/assets/222dfc92-398f-485e-bde2-958bc26deec5" />
 <br>
  9. Changed the <code> Network Adapter </code> to be <code> Custom: Specific virtual network </code> and selected <code> VMnet2 </code> as the option <br> <br> <img width="558" height="492" alt="image" src="https://github.com/user-attachments/assets/616c8f47-32ef-4cb2-9566-ca608707ed34" />
 <br>
  10. Verified settings one last time <br> <br> <img width="320" height="314" alt="image" src="https://github.com/user-attachments/assets/ac6ef15f-653d-4d94-a99d-9bfede615fa5" />
 <br> <br>

The VM <code> ActiveDirectory-DC01 </code> has now been created <br> <br> <img width="956" height="504" alt="image" src="https://github.com/user-attachments/assets/c4bdf747-4c7d-4ea6-857a-6bff3469de2e" /> 
</details>

## INSTALLING WINDOWS SERVER 2022 TO ACTIVEDIRECTORY-DC01

Windows Server 2022 must now be installed onto the VM and undergo the first-time configuration

<details>
  <summary> <h4> Installing Windows Server 2022 onto ActiveDirectory-DC01 </h4>  </summary>
  1. Mounted the <code> Windows Server 2022 ISO </code> onto the VM <br> <br> <img width="556" height="496" alt="image" src="https://github.com/user-attachments/assets/1dd4dc99-1eca-4027-9a11-835f182285c8" />
 <br>
  2. Started the installation process for <code> Windows Server 2022 ISO </code> <br> <br> <img width="957" height="502" alt="image" src="https://github.com/user-attachments/assets/d804a42b-ab94-4594-9087-7535c18c7078" /> <br>
  3. Verified the correct Operating System (OS) was being installed <code> (Windows Server 2022 ISO Evaluation Edition Desktop Experience) </code> <br> <br> <img width="510" height="383" alt="image" src="https://github.com/user-attachments/assets/39bb8d09-2be7-4d4a-be0e-53629b57779f" />
 <br>
  4. Read through the <code> EULA </code> and accepted the <code> Microsoft Software Licensing Terms </code> <br> <br> <img width="516" height="383" alt="image" src="https://github.com/user-attachments/assets/624f9b91-70ca-496c-9708-0d66233c76ac" />
 <br>
  5. Chose <code> Custom Installation </code> since this is a brand new installation of the OS <br> <br> <img width="515" height="380" alt="image" src="https://github.com/user-attachments/assets/1eb1ec92-d95c-4115-9437-004e5ba3f150" /> <br>
  6. Due to Windows automatically making partitions, I chose the <code> 60GB of unallocated space </code> for the installation <br> <br> <img width="516" height="384" alt="image" src="https://github.com/user-attachments/assets/60c9007d-05a9-45f0-b8f5-39525038881e" />
 <br>
  7. Allowed the installation to execute before the automatic restart of the VM <br> <br> <img width="513" height="384" alt="image" src="https://github.com/user-attachments/assets/fa73bc88-d1ce-4a31-8c7a-94931bc81333" />
 <br>
  8. Once the installation finished, the Administration password had to be configured <br> <br> <img width="515" height="382" alt="image" src="https://github.com/user-attachments/assets/d9a9e6e6-5f4f-44bc-aebf-ce7b5a30f891" />
 <br>
  9. Normally the Password would follow the protocols of password complexity, but for the sake of this lab, I am keeping it to <code> P@ssw0rd </code> and will add it to a Password Manager like <code> LastPass </code> for remembering later onwards if the password has been forgotten <br> <br> <img width="510" height="377" alt="image" src="https://github.com/user-attachments/assets/1733f392-e330-43e2-a1a5-b614f2711e28" />
 <br> 
  10. Verified password had been successfully changed at login <br> <br> <img width="512" height="381" alt="image" src="https://github.com/user-attachments/assets/7a61bb00-4af7-462e-9579-e3b4502abaa0" />
 <br>
  <code> Windows Server 2022 Evaluation Edition (Desktop Experience) </code> has now been successfully installed onto <code> ActiveDirectory-DC01 </code> <br> <br> <img width="512" height="387" alt="image" src="https://github.com/user-attachments/assets/ea8b1c78-5d79-4686-878e-d0cb353f9a0c" />
 <br>
  For personal preference, I also installed VMTools to match the same resolution as my monitor <br> <br> <img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/5fc48a59-1a26-4cbf-912d-c0d48a7dfa43" />
 <br>
  </details>

### RENAMING THE SERVER

Since the Server name is still set to its default, I went ahead and changed the name of the Server 

 <details>
  <summary>  <H4> RENAMING THE SERVER </H4>  </summary>

  Since the server does not have a proper name, I went ahead and renamed the server as follows:

  1. Went to <code> local server </code> <br> <br> <img width="958" height="503" alt="image" src="https://github.com/user-attachments/assets/47b089b4-03a9-4b93-8213-5bd9af9b5bbd" />
 <br>
  2. Went to <code> System Properties </code> <br> <br> <img width="275" height="294" alt="image" src="https://github.com/user-attachments/assets/c1d90f10-69c0-465c-935d-43171e60192f" />
  3. Changed the Computer Name to <code> ACTIVEDIRECTORY-DC01 </code> <br> <br> <img width="269" height="284" alt="image" src="https://github.com/user-attachments/assets/66acf201-b130-4292-8432-54f0a4e36d83" />
 <br>
  4. Restarted the VM and verified the name change went into effect <br> <br> <img width="816" height="287" alt="image" src="https://github.com/user-attachments/assets/fe165546-b6f0-4548-9885-acbe17ea754f" />
 <br>
</details>

### ASSIGNING A STATIC IP TO `ACTIVEDIRECTORY-DC01`

Since the Domain Controller is a critical server of the Active Directory, a Static IP is fundamental in order for the Workstations to be able to communicate with the Domain Controller via the DNS Servers. Otherwise nobody would be able to login

<details>
  <summary> <h4> ASSIGNING A STATIC IP TO TO <code> ACTIVEDIRECTORY-DC01 </code> </h4> </summary>
  1. Clicked on <code> Local Server </code> and went to <code> Ethernet0 </code> <br> <br> <img width="942" height="431" alt="image" src="https://github.com/user-attachments/assets/1fe51b4d-d1e3-4ac4-ac84-8813cb9944fb" />
 <br>
  2. Went to <code> Properties </code> and selected <code> Internet Protocol Version 4 (TCP/IPv4) </code> <br> <br> <img width="702" height="374" alt="image" src="https://github.com/user-attachments/assets/7899ba6f-4e55-4657-822f-18c1b709f21d" />
 <br>
  3. Set the Static IP to <code> 192.168.10.10 </code> as a simple layout for the purpose of this lab. Also set the subnet to <code> 255.255.255.0 </code> to define the local network boundary which locks the first three octets, being <code> 192.168.10 </code> whilst allowing up to 254 VMs to communicate to each other via the same isolated sandbox. Additionally, using the preferred DNS as <code> 127.0.0.1 </code> as a loopback means that it is a universal technical code looping back into itself, and is hardcoded into every computer operating system. <br> <br> <img width="707" height="371" alt="image" src="https://github.com/user-attachments/assets/3f5002dd-c469-430a-b04f-c63423f8122c" />
 <br>
</details>

### SETTING UP A CORPORATE DOMAIN

Now it is time to shift from the Workgroup (individual networks) to a Domain (Managed network). Once the Domain Controller has been configured properly, the Corporate Domain needs to be set up in order for other computers to be able to locate and join the Domain       

<details>
  <summary> <h4> SETTING UP A CORPORATE DOMAIN </h4> </summary>
  1. <code> ISSUE </code> When I first was trying to figure out how to start setting up the Corporate Domain, I was not sure where to start from the Dashboard <br> <br> <img width="956" height="417" alt="image" src="https://github.com/user-attachments/assets/80870eb3-0343-46fb-b428-4a3274ba4ce6" />
 <br>
  2. <code> RESOLUTION </code> I found out through some Googling, that I had to <code> Install the Active Directory Domain Service Role </code>, then <code> Promote the Active Directory to a Domain Controller </code> so I clicked onto <code> Manage </code> and then open the <code> Add Roles and Features Wizard </code> <br> <br> <img width="957" height="417" alt="image" src="https://github.com/user-attachments/assets/c9661290-c430-412c-b34d-806d168ade6c" />
 <br>
  3. Clicked on <code> Role-based or feature-based installation </code> <br> <br> <img width="491" height="346" alt="image" src="https://github.com/user-attachments/assets/5131642c-d83a-4cff-a5f7-6083ba802636" />
 <br>
  4. Selected the <code> ActiveDirectory-DC01 Server </code> from the list <br> <br> <img width="491" height="348" alt="image" src="https://github.com/user-attachments/assets/751b0a0c-360b-4de7-aa87-c6deb1f21dcd" />
 <br>
  5. Added <code> Active Directory Domain Services </code> as a Server Role <br> <br> <img width="622" height="353" alt="image" src="https://github.com/user-attachments/assets/0ae8d974-6d96-4d1a-899a-cde8e4817481" />
 <br>
  6. Verified that features such as <code> Group Policy Management </code> , <code> Remote Server Administration Tools </code>, and <code> Windows PowerShell </code> were being added <br> <br> <img width="488" height="344" alt="image" src="https://github.com/user-attachments/assets/4e60f1f5-2306-4fe0-b693-350a45860ff6" />
 <br>
  7. Installed the <code> Active Directory Domain Services </code> role and verified automatic restart if required <br> <br> <img width="491" height="347" alt="image" src="https://github.com/user-attachments/assets/1beebee2-42d3-40ca-968d-4adef52c4cb6" />
 <br>
  8. Promoted the server to a <code> Domain Controller </code> <br> <br> <img width="489" height="348" alt="image" src="https://github.com/user-attachments/assets/9277e671-461d-470d-b435-19f48fa48ab8" />
  <br>
  9. Clicked on <code> Add a new forest </code> and renamed the root domain to an example company: <code> nexus.local </code> 
 <br> <br>
  10. Verified the functional levels, the <code> Domain Name System (DNS) Server </code> and <code> Global Catalog (GC) </code> is checked, and typed the password for the <code> Directory Services Restore Mode </code> as a safe-mode password. This is for if the database needs to be taken offline and repaired. Once again, the <code> Password Complexities </code> would be adhered to, but for the sake of the lab, <code> P@ssw0rd </code> will be used as the example password <br> <br> <img width="491" height="364" alt="image" src="https://github.com/user-attachments/assets/a82e2a3d-b3ec-4ea2-b1dc-f9fd593760fe" />
 <br>
  11. <code> ISSUE </code> I got a weird warning that I did not quite understand regarding the <code> DNS delegation </code> <br> <br> <img width="488" height="365" alt="image" src="https://github.com/user-attachments/assets/c6121a95-e3bd-43da-8829-93326bf3082e" />
  12. <code> RESOLUTION </code> Upon further Googling, it appeared that this error was normal due to Windows looking for a parent DNS server to give authorized permissions. Since there was no parent zone, Windows flagged it as a warning to make sure there was no typos and prevent any kind of mistake. Verified that <code> Create DNS delegation </code> checkbox is unchecked. This is because this Domain Controller is the highest authority and there is no parent DNS, so it is unnecessary to check the option.  Clicked <code> Next </code> to continue with the installation <br> <br> <img width="486" height="359" alt="image" src="https://github.com/user-attachments/assets/c810d74d-9e98-48e9-b5f5-310f21a70d36" />
 <br>
  13. Verified the name of the NETBIOS domain name was spelt correctly as <code> NEXUS </code> <br> <br> <img width="494" height="362" alt="image" src="https://github.com/user-attachments/assets/3dd135fd-f47f-4d17-9a0a-59455950a13d" />
 <br>
  14. Verified the <code> PATHS </code> locations and ensured they are all correct. The <code> DATABASE </code> folder houses all raw data, the <code> LOG FILES </code> folder tracks whatever modifications are made to the data in real time before it is written to the main database, and the <code> SYSVOL </code> folder is a public folder across all Domain Controllers which then send login scripts and Group Policy configurations to all client workstations. Due to nothing needing to be modified, the pathings are left on the <code> Default C: Drive Paths </code> <br> <br> <img width="500" height="361" alt="image" src="https://github.com/user-attachments/assets/102dd798-e4de-45d3-ba6a-be0f6b8fe76d" />
 <br>
  15. Verified all final configurations of the <code> Active Directory Domain Services Configuration Wizard </code> <br> <br> <img width="488" height="362" alt="image" src="https://github.com/user-attachments/assets/048dac26-da0e-4737-8ba5-66a4c06d1b9d" />
  16. Ran the <code> PREREQUISITE CHECK </code> and validated so Active Directory Domain Services can be installed on this VM. There were a few warnings that popped up, but I recalled looking them up on Google and not finding anything that I needed to worry about. Continued with the installation <br> <br> <img width="487" height="361" alt="image" src="https://github.com/user-attachments/assets/1c1b9a41-9591-4fda-b0e2-e027b740a0e5" />
 <br>
  17. Restarted the VM and completed the installation of the <code> Active Directory Domain Services </code> <br> <br> <img width="949" height="504" alt="image" src="https://github.com/user-attachments/assets/7118dc74-176c-4417-8df8-f0237eacc8d0" />
 <br>
  18. The Domain has now changed to <code> NEXUS/Administrator </code> <br> <br> <img width="950" height="452" alt="image" src="https://github.com/user-attachments/assets/27a9286d-fff1-4dd9-830d-a0d506a711f2" />
 <br>

 <code> ActiveDirectory-DC01 </code> has now been promoted to a Domain Controller of the <code> NEXUS </code> Corporate Domain <br> <br> <img width="950" height="413" alt="image" src="https://github.com/user-attachments/assets/552b80c8-26c5-497c-8052-57f83d434120" />
 <br>
</details>

### DNS CHECK AND VALIDATION

Validate that the DNS is functioning properly

<details>
  <summary> <h4> DNS CHECK AND VALIDATION </h4>  </summary>

  1. Clicked on <code> Local Server </code> and clicked on <code> Ethernet </code> <br> <br> <img width="956" height="437" alt="image" src="https://github.com/user-attachments/assets/9a91dbf8-f684-4602-853a-7df0840d5fce" />
 <br>
  2. As per the screenshot, the <code> DNS </code> is set to <code> 127.0.0.1 </code> <br> <br> <img width="730" height="383" alt="image" src="https://github.com/user-attachments/assets/05162b79-693f-409a-af24-ea4d2e16cab6" />
 <br>
 Everything is according to order
</details>

### VM SNAPSHOT (ROLLBACK PLAN)

The final part of this phase is taking a VM snapshot. That way, if anything goes wrong or there is a need to revert to a functioning build, the VM can be rolled back to a previous working state

<img width="942" height="419" alt="image" src="https://github.com/user-attachments/assets/338d63fb-c9a2-46de-b51f-a488d9ced6f3" />

## END OF PHASE 1

## PHASE 2: POWERSHELL SCRIPTING AND AUTOMATION

### CREATING A CSV DATA SHEET

In order to add the fictional employees to the Active Directory, a Comma-Separated Value (CSV) file would make it easier for data to be read by the PowerShell script

<details>
  <summary> <h4> CREATING THE CSV DATA SHEET </h4>  </summary>
  
  1. Opened up Notepad and created blocks of text which contained the following variables: <code> FirstName, LastName, JobTitle, Department, Group </code> <br> <br> <img width="727" height="282" alt="image" src="https://github.com/user-attachments/assets/2cc547ce-2960-4fd7-b266-85c4aed685f4" />
 <br>
  2. Saved the data as <code> corporate_roster.csv </code> <br> <br> <img width="668" height="221" alt="image" src="https://github.com/user-attachments/assets/74cec8f1-7b90-49ff-8321-c489123fedba" />
 <br>

The CSV file has now been created
</details>

In creating the CSV file, using `Headers` such as `FirstName, LastName, JobTitle, Department, & Group` will act as `variables` for the code. The PowerShell script will then read out the words and automatically map them out according to how the `variables` are set up in the `.CSV` file. Meanwhile, the other part of the PowerShell script will automatically place them inside their proper departments based on the specific group codes such as `GG-IT-Staff, GG-IT-Admins, GG-HR-Staff` etc.

### CREATING THE AUTOMATED POWERSHELL SCRIPT

The next step would be creating and implementing an automated PowerShell script. When I first learned how to use Active Directory, I was manually adding Organizational Units (OUs) and users. But this process is quite tedious. Someone suggested implementing a PowerShell script to me. So I thought of the conditions of the PowerShell script to automate this process. It would have to:

1. Set up all the OUs and Sub-OUs for different countries of the fictional corporation `Nexus`, along with OUs such as `Computers`, `Service Machines`, `Servers`, and `Users`, which then would be divided into `HR`, `IT`, `Sales`, `Finance`, and `Miscellaneous Employees`
2. Automate creating all 100 employees based on their `Name`, `Department`, `Position`, and `Region`
3. Automate putting them all into their appropriate Sub-OUs for their departments
4. Implement the condition of changing their password upon their first login 

Since I am unfamiliar on the language and syntax of PowerShell scripting, for the sake of this lab I had Google Gemini AI construct a PowerShell automation script for me. I did however look at the code and wrote comments to help further my understanding of what the code is doing with my written comments in said code.

```powershell
# Advanced Multi-National Active Directory Provisioning Script
# Target Domain: nexus.local

# Import all functions of Active Directory into PowerShell script for automated actions
Import-Module ActiveDirectory

# Establish baseline domain variables
$DomainDN = (Get-ADDomain).DistinguishedName
$RootOUName = "Nexus_Enterprise"
$RootOUPath = "OU=$RootOUName,$DomainDN"

# Create if conditional of Top-Level Master Container if it does not exist
if (-not (Get-ADOrganizationalUnit -Filter "Name -eq '$RootOUName'")) {
    New-ADOrganizationalUnit -Name $RootOUName -Path $DomainDN -Description "Master Enterprise Framework"
    Write-Host "Created Root Enterprise Container." -ForegroundColor Green
}

# Define all geographic regions and secondary asset containers as instructed in the prompt
$Regions = @("USA", "Europe", "Asia")
$AssetContainers = @("Computers", "Service Machines", "Servers", "Users")
$Departments = @("HR", "IT", "Sales", "Finance", "Miscellaneous Employees")

# Nested For Each loops will trigger creating and generating the regions along with said departments

# Additionally, Dynamic Pathing will be used in more For Each loops looking for each Region/Department column through each line of the CSV file

# Create Dynamic Infrastructure-as-Code Folder Generation as a For Each Loop
foreach ($Region in $Regions) {
    $RegionPath = "OU=$Region,$RootOUPath"
    
    # Generate Region OU
    if (-not (Get-ADOrganizationalUnit -Filter "Name -eq '$Region'" -SearchBase $RootOUPath -SearchScope OneLevel)) {
        New-ADOrganizationalUnit -Name $Region -Path $RootOUPath
        Write-Host "Created Regional OU: $Region" -ForegroundColor Green
    }
    
    # Generate baseline asset sub-folders inside each region
    foreach ($Asset in $AssetContainers) {
        $AssetPath = "OU=$Asset,$RegionPath"
        if (-not (Get-ADOrganizationalUnit -Filter "Name -eq '$Asset'" -SearchBase $RegionPath -SearchScope OneLevel)) {
            New-ADOrganizationalUnit -Name $Asset -Path $RegionPath
            Write-Host "  -> Created Asset OU: $Asset inside $Region" -ForegroundColor Cyan
        }
        
        # If asset folder is "Users", nest departmental sub-folders inside it
        if ($Asset -eq "Users") {
            foreach ($Dept in $Departments) {
                if (-not (Get-ADOrganizationalUnit -Filter "Name -eq '$Dept'" -SearchBase $AssetPath -SearchScope OneLevel)) {
                    New-ADOrganizationalUnit -Name $Dept -Path $AssetPath
                    Write-Host "    --> Created Department OU: $Dept inside $Region Users" -ForegroundColor Yellow
                }
            }
        }
    }
}

# Import corporate roster data sheet and initiate user injection pipeline
$RosterPath = "C:\corporate_roster.csv"
$Employees = Import-Csv -Path $RosterPath

# A combination of a For Each loop and If conditional will generate the users, set the password, define their region and position, and force a password change upon login

foreach ($User in $Employees) {
    # Generate corporate SamAccountNames
    $SAMAccountName = ($User.FirstName.Substring(0,1) + $User.LastName).ToLower()
    $UserPrincipalName = "$SAMAccountName@nexus.local"
    $DisplayName = "$($User.LastName), $($User.FirstName)"
    
    # Construct target destination path based on user's specific region and department columns
    $TargetOUPath = "OU=$($User.Department),OU=Users,OU=$($User.Region),$RootOUPath"
    
    # Secure password string assignment as minimum default parameters
    $SecurePassword = ConvertTo-SecureString "P@ssw0rd" -AsPlainText -Force
    
    # Verify user profile uniqueness and enable a forced password change at start of login before running provisioning deployment
    if (-not (Get-ADUser -Filter "SamAccountName -eq '$SAMAccountName'")) {
        New-ADUser -Name $DisplayName `
                   -SamAccountName $SAMAccountName `
                   -UserPrincipalName $UserPrincipalName `
                   -GivenName $User.FirstName `
                   -Surname $User.LastName `
                   -Title $User.JobTitle `
                   -Department $User.Department `
                   -Path $TargetOUPath `
                   -AccountPassword $SecurePassword `
                   -ChangePasswordAtLogon $true `
                   -Enabled $true
                   
        Write-Host "Successfully provisioned employee: $SAMAccountName into $TargetOUPath" -ForegroundColor Green
    } else {
        Write-Host "Account $SAMAccountName already exists. Skipping." -ForegroundColor Yellow
    }
}

```
<details>
  <summary> <h4> IMPLEMENTING THE AUTOMATION POWERSHELL SCRIPT </h4>  </summary>
  1. Opened up PowerShell ISE and verified the code was pasted properly <br> <br> <img width="866" height="356" alt="image" src="https://github.com/user-attachments/assets/69b05c66-eca5-4268-9848-a8c93f7a74f5" />
 <br>
  2. Ran the PowerShell Script <br> <br> <img width="596" height="250" alt="image" src="https://github.com/user-attachments/assets/2cc43b0f-cb58-4a7b-b1cf-05ee8bbf47f5" />
 <br> <br> <img width="623" height="246" alt="image" src="https://github.com/user-attachments/assets/6d8db1a0-61b0-4b72-b125-244f2ffe5362" />
 <br> <br> <img width="623" height="253" alt="image" src="https://github.com/user-attachments/assets/4991d819-de35-42f3-b4f4-330f5c52e1d4" />
 <br>

  Through the use of PowerShell scripting automation, all OUs have been set up for the <code> Nexus Corporation </code> <br> <br> <img width="518" height="323" alt="image" src="https://github.com/user-attachments/assets/a32ea900-7f18-489e-886d-202ffe35932a" />
 <br>
</details>

### SAVING THE SNAPSHOT OF PHASE 2 AS PART OF THE ROLLBACK PLAN

To conclude Phase 2, I took a snapshot after the PowerShell script automated the user accounts and OUs 

<img width="955" height="431" alt="image" src="https://github.com/user-attachments/assets/62fbe4a1-db61-4cef-99e3-10d5fff6958b" />

## END OF PHASE 2

## PHASE 3: WORKSTATION INTEGRATION AND DOMAIN JOINING

This phase will focus on the `end-user client workstation node`. The goal is to integrate it into the centralized enterprise network set up in `VMWare Workstation Pro`. By deploying a `virtualized client machine`. It will then need to its manual network parameters to be configured to point directly to the primary `Domain Controller`. Once it can see the `Domain Controller`, it will then formally join the Domain and network. Thus establishing the communication pipeline required to execute `Active Directory User Management` and `Help Desk Ticketing Operations`. The client machine will also have minimal resources since it does not need as many for its operations.

<details>
  <summary> <h4> INSTALLING THE CLIENT MACHINE </h4>  </summary>

  1. Chose <code> Typical Installation </code> <br> <br> <img width="320" height="317" alt="image" src="https://github.com/user-attachments/assets/3ce26e8c-921c-4b93-89ea-c8be3a53a629" />
 <br>
  2. Chose <code> I will install the operating system later </code> <br> <br> <img width="323" height="317" alt="image" src="https://github.com/user-attachments/assets/aed5c37e-4c4a-4229-b231-8193ff210a04" />
 <br>
  3. Verified that the ISO being installed is Windows 11 <br> <br> <img width="329" height="318" alt="image" src="https://github.com/user-attachments/assets/ca075ccf-ebaa-476f-a76b-513f8d41f06c" />
 <br>
  4. Changed the client VM to <code> WINDOWS11CLIENT-1 </code> and ensured the proper location for the VM <br> <br> <img width="317" height="314" alt="image" src="https://github.com/user-attachments/assets/583f29bb-4695-4318-8b83-c7c2b3d4432f" />
 <br>
  5. Verified the encryption password for TPM is <code> P@ssw0rd </code> <br> <br> <img width="323" height="326" alt="image" src="https://github.com/user-attachments/assets/86800c1f-0392-47bb-a590-5429b94c75aa" />
 <br>
  6. Allocated maximum disk size to <code> 64GB </code> to the virtual HDD and store as a single file <br> <br> <img width="317" height="322" alt="image" src="https://github.com/user-attachments/assets/dadf7978-efaf-434d-a29e-59dc8385da18" />
 <br>
  7. Customized hardware to allocate <code> 64GB of storage, 2GB of RAM, 1 CPU core with 2 processors, and VMNet2 as the Network Adapter </code> <br> <br> <img width="323" height="314" alt="image" src="https://github.com/user-attachments/assets/05563c30-f681-4930-a6b2-40000e7638e9" />
 <br>

 The client VM has now been configured <br> <br> <img width="949" height="411" alt="image" src="https://github.com/user-attachments/assets/d6a629de-ccda-434f-a81b-60fc1fa1bb3f" />
 <br>

 8. Installed <code> Windows 11 Evaluation Edition </code> and started configuration <br> <br> <img width="513" height="386" alt="image" src="https://github.com/user-attachments/assets/95b88000-6041-4416-ad60-481af3e139b0" />
 <br>
 9. Named the workstation <code> <img width="513" height="386" alt="image" src="https://github.com/user-attachments/assets/6108d9e4-0351-40da-aa44-d002d256b23f" />
 </code>
 10. set the password as <code> password </code> for the sake of simplicity for this lab <br> <br> <img width="509" height="377" alt="image" src="https://github.com/user-attachments/assets/005d8947-203e-4b56-b92c-278e272a3cc0" />
 <br>
 11. Chose the number <code> 1 </code> as the answer for the security questions <br> <br> <img width="509" height="375" alt="image" src="https://github.com/user-attachments/assets/d75a2c1f-ca92-41e9-8822-07d461322475" />
 <br>
 12. Turned off all optional features <br> <br> <img width="512" height="374" alt="image" src="https://github.com/user-attachments/assets/ae10eb37-2da3-49ed-8d20-ec9557baaa38" />
 <br>
 13. Installed <code> VMware Tools </code> to bring native resolution to the VM <br> <br> <img width="956" height="434" alt="image" src="https://github.com/user-attachments/assets/6bd0477e-b7ee-4e0e-b9d7-145c97cc0237" />
 <br>
The client machine is now installed
</details>

### CONFIGURING THE STATIC IP AND DNS

The `IP address` and `DNS` has to be configured to be `static`. The `DNS` will be configured to be same as the `Domain Controller Static IP`

<img width="427" height="311" alt="image" src="https://github.com/user-attachments/assets/76b1c532-7f3e-4a09-b3a9-4c67241f0b4d" />

#### ISSUE

When trying to verify if `CLIENT-01` could see the network on the `Domain Controller` it was timing out when using the command `nslookup nexus.local`

<img width="548" height="327" alt="image" src="https://github.com/user-attachments/assets/b4e4c112-9bbd-4cc7-97ed-3e244fa4382a" />

#### RESOLUTION

To resolve the issue, I looked into adding an inbound rule for the Firewall

<details>
  <summary> <h4> RESOLVING THE ISSUE </h4>  </summary>
  1. Opened up <code> Windows Firewall </code> <br> <br> <img width="669" height="386" alt="image" src="https://github.com/user-attachments/assets/9212422e-bcc4-4217-b03c-875bd77da766" />
 <br>
  2. Went to <code> Inbound Rules </code> and ensured <code> IPv4 ICMP (Echo Request-In </code> was checked
</details>

Now to verify if the server can be reached, the `ping` command is tested on the IP address `192.168.10.10`

<img width="551" height="313" alt="image" src="https://github.com/user-attachments/assets/471bec7d-b9d7-4530-9257-f35bf4d326bb" />

And to verify the server can be reached, I used the command `nslookup nexus.local`

<img width="958" height="451" alt="image" src="https://github.com/user-attachments/assets/343769d3-3290-4ee3-b4b9-191345d82716" />

The `DNS Request` timed out, because there is no `Reverse Lookup Zone` for the `Server's IP Address`, but does not really matter for the lab

### JOINING THE CLIENT MACHINE TO THE DOMAIN NETWORK

Now that the the Client Machine has been verified to detect the domain, the next step is to join `CLIENT-01` to the `Domain Network`

<details>
  <summary> <h4> JOINING THE CLIENT MACHINE TO THE DOMAIN NETWORK </h4>  </summary>
  1. Pressed <code> Windows Key + R </code>, opened up <code> Run </code> and typed <code> sysdm.pl </code>
  2. Opened up <code> System Properties </code> <br> <br> <img width="212" height="237" alt="image" src="https://github.com/user-attachments/assets/be1a61a3-02e6-439d-afb0-0f98a2f901fc" />
 <br>
  3. Clicked on <code> Change </code> <br> <br> <img width="379" height="246" alt="image" src="https://github.com/user-attachments/assets/48ecf93c-7a93-46d8-9d6f-984dd1cf97fd" />
 <br>
  4. Changed the option to <code> Domain </code> and entered <code> nexus.local </code> <br> <br> <img width="398" height="248" alt="image" src="https://github.com/user-attachments/assets/45d1e7c0-6157-4836-8981-c95f86a45913" />
 <br>
  5. <code> ISSUE </code4> an error popped up when trying to enter the domain <br> <br> <img width="378" height="260" alt="image" src="https://github.com/user-attachments/assets/389f7dd2-01ed-4ff6-bd92-ff511d69e26e" />
 <br>
  6. <code> RESOLUTION </code> the domain controller VM was paused, which caused the issue. Turned it back on and it fixed the issue <br> <br> <img width="800" height="367" alt="image" src="https://github.com/user-attachments/assets/cd3776a9-9970-4fde-844d-ff987bfb79c8" />
 <br>
  7. Entered the <code> username </code> and <code> password </code> <br> <br> <img width="728" height="334" alt="image" src="https://github.com/user-attachments/assets/0197a72c-6292-4543-947a-a3f9e714682a" />
 <br>
  The client machine is now onto the domain and has a welcome message <br> <br> <img width="797" height="380" alt="image" src="https://github.com/user-attachments/assets/112a5015-4e70-405d-839a-97b3ebfd52a8" />
 <br>
</details>

`CLIENT-01` is now joined onto the network

<img width="959" height="452" alt="image" src="https://github.com/user-attachments/assets/4afdef62-e7c4-4905-8544-1e2ce0efd958" />

`NOTE:` When logging in, I had to login as `NEXUS\administrator` and would log into `CLIENT-01` 

Now I am logged in as the `Administrator` of `NEXUS.local`

<img width="957" height="453" alt="image" src="https://github.com/user-attachments/assets/d258221c-940a-438e-b6cb-3d9b1f57701b" />

`CLIENT-01` is also shown onto the `Computers` side of `ACTIVEDIRECTORY-DC01`

<img width="957" height="433" alt="image" src="https://github.com/user-attachments/assets/526100ce-6a58-4f0d-a59b-8e8497917f29" />

### MAKING USER ACCOUNTS AND A STRUCTURED ORGANIZATIONAL UNIT

The next thing is to create some `Standard User Accounts` for which `CLIENT-01` can log into to simulate some employees. I will also make a `Structured Organizational Unit` for the `IT Staff` and a `Network Administrator` account for some of the `IT Staff`

<details>
  <summary> <h4> MAKING STANDARD USER ACCOUNTS AND A STRUCTURED ORGANIZATIONAL UNIT </h4>  </summary>
  1. Created <code> New Organizational Unit </code> called <code> Nexus Users </code> <br> <br> <img width="518" height="323" alt="image" src="https://github.com/user-attachments/assets/cd480c05-b4a3-4168-af7c-45c749a5c3e1" />
 <br>
  2. Created <code> New Organizational Unit </code> called <code> IT Staff </code> <br> <br> <img width="528" height="344" alt="image" src="https://github.com/user-attachments/assets/c8c2c696-84d3-4417-a85c-f0beea00a5ca" />
 <br>
  3. Created <code> New Organizational Unit  </code> called <code> Standard Employees </code> <br> <br> <img width="527" height="339" alt="image" src="https://github.com/user-attachments/assets/7490d74e-54c9-487b-89b8-e01e147870e7" />
 <br>
  4. I took <code> David Taylor </code> from the <code> US IT Department </code> as he will be one of the <code> IT Staff </code> with administrative privileges <br> <br> <img width="542" height="379" alt="image" src="https://github.com/user-attachments/assets/99fc8099-c3d0-42eb-b9ea-21537186ecee" />
 <br>
  5. Added <code> David Taylor </code> to the group <code> Domain Admins </code> to make him a senior <code> Network Administrator </code> <br> <br> <img width="586" height="346" alt="image" src="https://github.com/user-attachments/assets/b2aeb5e5-7523-4b7f-9e5d-9096d206e9c6" />
 <br>
  6. Verified <code> David Taylor's </code> login information <br> <br> <img width="563" height="368" alt="image" src="https://github.com/user-attachments/assets/f283b445-2094-4092-a342-c33bdd31f860" />
 <br>
  7. Logged in and verified <code> the user password must be changed at login </code> <br> <br> <img width="958" height="406" alt="image" src="https://github.com/user-attachments/assets/d12d496c-0b86-4e44-bbf7-765da25df93c" />
 <br>
  8. Changed the password to <code> P@ssw0rd123 </code> for simplicity's sake for the lab. Otherwise I would have had it changed to a more complex password adhering to <code> Password Complexity Protocols </code>

  <code> David Taylor's </code> user account has been created on <code> CLIENT-01 </code> <br> <br> <img width="954" height="431" alt="image" src="https://github.com/user-attachments/assets/b229137b-ae38-43d0-ad6e-209f40d4d382" />
 <br>

 The next thing to do is to test out a <code> Standard User Account </code>. For this, I will use the employee <code> Aaron English </code> from the <code> USA Finance Department </code>

 1. Verified <code> Aaron English's </code> login information <br> <br> <img width="268" height="348" alt="image" src="https://github.com/user-attachments/assets/57dc9070-6c5a-4cca-a295-46902203a688" />
 <br>
 2. The password must be changed, so again it is set to <code> P@ssw0rd123 </code> for simplicity <br> <br> <img width="258" height="368" alt="image" src="https://github.com/user-attachments/assets/93dca4c3-ccc4-4f2b-964b-19b54009d54f" />
 <br>
<code> Aaron Taylor's User Account </code> has been created as shown here <br> <br> <img width="957" height="432" alt="image" src="https://github.com/user-attachments/assets/7c92b59d-1658-427c-bee3-a16cf0e389b7" />
 <br> 
</details>

 To verify that `Aaron Taylor's User Account` has limited access, the `UAC` appears for `Changing Network Connections` 
 
 <img width="952" height="422" alt="image" src="https://github.com/user-attachments/assets/8565871d-9cd2-4ed2-9b8c-fe441b85705e" />

 ### MAKING THE SNAPSHOTS FOR PHASE 3

 The final step is to make a `Snapshot` for both `ACTIVEDIRECTORY-DC01` and `CLIENT-01`

 #### ACTIVEDIRECTORY-DC01 SNAPSHOT

 <img width="956" height="452" alt="image" src="https://github.com/user-attachments/assets/d3cd7705-0961-4ebb-a596-29288fec86f9" />

 #### CLIENT-01 SNAPSHOT

 <img width="958" height="458" alt="image" src="https://github.com/user-attachments/assets/2f79183c-9fb3-46ca-aa90-f4759bb2062c" />

 ## END OF PHASE 3

 ## PHASE 4: GROUP POLICIES, SCENARIOS, AND SUPPORT TICKETS

 ### PREREQUISITES: GROUP POLICIES

 Now that `CLIENT-01` has been joined to the network and there are different `User Accounts` for the Client Workstations, the next thing is to establish `Group Policy Objects` (GPOs) to ensure that there are basic restrictions and secure limitations for the Nexus Employees.

### DEFAULT DOMAIN POLICY MODIFICATION

<details>
  <summary> <h4> DEFAULT DOMAIN POLICY MODIFICATION </h4>  </summary>
1. Opened up <code> Group Policy Management </code> <br> <br> <img width="956" height="434" alt="image" src="https://github.com/user-attachments/assets/61891ef7-05fe-48aa-92eb-9773d2ef8027" />
 <br>
2. Opened up <code> Default Domain Policy </code> <br> <br> <img width="953" height="431" alt="image" src="https://github.com/user-attachments/assets/fd0ced7d-1c54-4323-83ad-3ee74d5087d4" />
 <br>

<h4> PASSWORD POLICY </h4>

Went to <code> Password Policy </code> via <code> Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies </code> <br> <br> <img width="502" height="358" alt="image" src="https://github.com/user-attachments/assets/ce965323-4fd5-4e1f-92ab-b174cea3ef81" />
 <br>

Changed the following:

<ul>
<li><code> Minimum password length </code> to <code> 12 characters </code> </li>
<li><code> Password must meet complexity requirements </code> set to <code> Enabled </code> </li>
<li><code> Enforce password history </code> set to <code> 24 passwords remembered </code> </li>  
</ul>

<img width="492" height="352" alt="image" src="https://github.com/user-attachments/assets/426fe59f-7812-4758-8efc-4fbf06bed221" />

<h4> ACCOUNT LOCKOUT POLICY </h4>

Changed the <code> Account Lockout Policy </code> to the following:

<ul>
<li><code> Account lockout threshold </code> set to <code> 5 invalid logon attempts </code> </li>
<li><code> Account lockout duration </code> set to <code> 30 minutes </code> </li>
<li><code> Reset account lockout counter after </code> set to <code> 30 minutes </code> </li>  
</ul>

<img width="544" height="352" alt="image" src="https://github.com/user-attachments/assets/32c9a515-c4ef-4df1-85ee-9626618174bb" />

</details>
 
### CORPORATE DESKTOP ENVIRONMENT POLICY

<details>
  <summary> <h4> CORPORATE DESKTOP ENVIRONMENT POLICY </h4>  </summary>

  1. Created new GPO called <code> GPO_CORPORATE_DESKTOP </code> under <code> Group Policy Objects </code> <br> <br> <img width="473" height="330" alt="image" src="https://github.com/user-attachments/assets/5de8a43a-12f0-4e0d-bc94-4ee62e30afb2" />
 <br>
  2. Went to <code>  </code> <br> <br> <img width="579" height="356" alt="image" src="https://github.com/user-attachments/assets/04632a0f-3649-4458-8bb7-3eb05a8fe656" />
 <br>
  3. Set <code> Desktop Wallpaper </code> to <enabled> , <code> Wallpaper Style </code> to <code> Fill </code> and <code> Name </code> to <code> Nexus </code>. Since this is a lab, I am leaving it to the default wallpaper <br> <br> <img width="428" height="384" alt="image" src="https://github.com/user-attachments/assets/1a50d040-65d4-4224-b8c4-8c86e6b014ea" />
 <br>
  4. Went to <code> User Configuration > Policies > Administrative Templates > Desktop </code> and set <code> Hide Internet Explorer </code> to <code> Enabled </code> <br> <br> <img width="599" height="375" alt="image" src="https://github.com/user-attachments/assets/bc8cb891-6d4d-4539-acc9-1f71b1123a86" />
 <br>
</details>

### CONTROL PANEL RESTRICTION POLICY

<details>
  <summary> <h4> CONTROL PANEL RESTRICTION POLICY </h4>  </summary>
  1. Created a new GPO under <code> Group Policy Objects </code> called <code> GPO_RESTRICT_CONTROLPANEL </code> <br> <br> <img width="476" height="335" alt="image" src="https://github.com/user-attachments/assets/37d8fd85-9234-4c49-b1a6-4be343dfb6e0" />
 <br>
  2. Went to <code> User Configuration > Policies > Administrative Templates > Control Panel </code> <br> <br> <img width="581" height="355" alt="image" src="https://github.com/user-attachments/assets/b7bab2aa-3fbd-4291-be9b-4c82c7f44e0f" />
 <br>
  3. Set <code> Prohibit access to Control Panel and PC Settings </code> to <code> Enabled </code> <br> <br> <img width="425" height="389" alt="image" src="https://github.com/user-attachments/assets/07fc0eb1-5dca-4ab7-92a1-f82e808ead80" />
 <br>
</details>

### DISABLE USB STORAGE POLICY

<details>
  <summary> <h4> DISABLE USB STORAGE POLICY </h4>  </summary>
  1. Created a new GPO under <code> Group Policy Objects </code> called <code> GPO_DISABLE_USB_STORAGE </code> <br> <br> <img width="470" height="325" alt="image" src="https://github.com/user-attachments/assets/51a7c5d7-12d5-43f6-a43a-2f7bfbd8498c" />
 <br>
  2. Went to <code> Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access. </code> <br> <br> <img width="653" height="356" alt="image" src="https://github.com/user-attachments/assets/3592ed68-de1b-4cf8-82ae-b9f3685f9594" />
 <br>
  3. Set <code> All Removable Storage classes: Deny all access </code> to <code> Enabled </code> <br> <br> <img width="437" height="394" alt="image" src="https://github.com/user-attachments/assets/5ee95395-83d6-4ffd-bd15-3b6066953d0f" />
 <br>
</details>

### LINKING GPOS

Since most of the employees will be under `Standard Employees`, I decided to link the GPOs I created to that particular OU

<img width="760" height="340" alt="image" src="https://github.com/user-attachments/assets/dd95d7ff-b23b-4e23-a447-cfc4b1cb44d7" />

<img width="148" height="59" alt="image" src="https://github.com/user-attachments/assets/e27a5230-646b-436c-a895-d3b6495db522" />

I also had to ask AI to make a new PowerShell Automation Script and made a new CSV called `standard_employees.csv`

<img width="713" height="286" alt="image" src="https://github.com/user-attachments/assets/b0e5f64c-e191-4fac-8958-5eb2eb3ac10d" />

This PowerShell Script written by Google Gemini should automate the users into `Standard Employees`

```powershell
Import-Module ActiveDirectory

# Target organizational mapping parameters
$TargetOU = "OU=Standard Employees,DC=nexus,DC=local"
$CSVPath  = "C:\standard_employees.csv"

# Verify CSV data path availability
if (-not (Test-Path $CSVPath)) {
    Write-Error "Data file not found at $CSVPath. Please make sure the file exists."
    return
}

# Import roster
$Employees = Import-Csv -Path $CSVPath

foreach ($Employee in $Employees) {
    # Generate unified enterprise usernames (First Initial + Last Name) -> clean lowercase strings
    $FirstInitial = $Employee.FirstName.Substring(0,1).ToLower()
    $LastNameClean = $Employee.LastName.Replace(" ","").ToLower()
    $Username = "$FirstInitial$LastNameClean"
    
    # Handle matching username collisions gracefully inside AD
    $Count = 1
    $BaseUsername = $Username
    while (Get-ADUser -Filter "SamAccountName -eq '$Username'") {
        $Username = "$BaseUsername$Count"
        $Count++
    }
    
    # Establish a default login password that complies with your new complex policy
    $SecurePassword = ConvertTo-SecureString "NexusEmp2026!" -AsPlainText -Force
    
    # Construct corporate profile params
    $UserParams = @{
        Name                  = "$($Employee.FirstName) $($Employee.LastName)"
        SamAccountName        = $Username
        UserPrincipalName     = "$Username@nexus.local"
        GivenName             = $Employee.FirstName
        Surname               = $Employee.LastName
        Department            = $Employee.Department
        Title                 = $Employee.JobTitle
        Path                  = $TargetOU
        AccountPassword       = $SecurePassword
        ChangePasswordAtLogon = $true
        Enabled               = $true
    }
    
    try {
        # Provision the user account
        New-ADUser @UserParams
        Write-Host "Successfully provisioned: $Username ($($Employee.FirstName) $($Employee.LastName)) -> Standard Employees OU" -ForegroundColor Green
    }
    catch {
        Write-Host "Failed to provision user entry: $($Employee.FirstName) $($Employee.LastName). Reason: $_" -ForegroundColor Red
    }
}
```
The PowerShell script had a successful completion

<img width="849" height="353" alt="image" src="https://github.com/user-attachments/assets/0f777bfb-bb9b-4c35-b693-88fb043b7894" />

And with it, all lower Nexus Employees are sorted under `Standard Employees`

<img width="536" height="335" alt="image" src="https://github.com/user-attachments/assets/4b7f5c5a-01af-42dd-8f15-541fe8ff33cb" />

I also made sure to do a manual GPO forced updated for the changes to take effect

<img width="954" height="413" alt="image" src="https://github.com/user-attachments/assets/349ac679-676b-49c2-a3bf-2f15722ca7d6" />

### VERFIFYING NEW CORPORATE POLICIES

Now that the GPOs and Corporate Policies have been set, I verified that they had taken effect by testing it under the employee `Aaron English` once more.

On Aaron's login, I made sure to do a `Forced Group Policy Update`

<img width="596" height="329" alt="image" src="https://github.com/user-attachments/assets/3c219a99-f279-4fea-894d-68e093b9238d" />

#### ISSUE

I ended up making a mistake somewhere along the way and Aaron was still able to open up `Control Panel`

<img width="946" height="407" alt="image" src="https://github.com/user-attachments/assets/73809efb-6a95-4a00-b1a5-109dc861b54e" />

#### RESOLUTION

To fix this issue, I did some research and it turned out the GPOs were being applied to a level below. Instead of being on `Standard Employees`, it should be on `Nexus Enterprise`.

I moved all `IT` roles to the `IT Staff` OU so the GPO restrictions would not affect them

<img width="520" height="334" alt="image" src="https://github.com/user-attachments/assets/e560c687-aa84-43c7-b816-fd7372e3b177" />

I then linked the GPOs created to `Nexus Enterprise` to ensure all users would have the same restrictions save the IT Staff, would have the same restrictions

<img width="736" height="329" alt="image" src="https://github.com/user-attachments/assets/a1e381e0-314e-46e2-a0dd-737925f2984d" />

I then did a `Forced GP Update` on `DC-01` and `CLIENT-01`

<img width="946" height="414" alt="image" src="https://github.com/user-attachments/assets/4a6eefff-7bbd-4c25-a8c8-3d8814f96cff" />

<img width="950" height="432" alt="image" src="https://github.com/user-attachments/assets/1b3d87b6-ab5d-45f6-8f63-f835f1699e22" />

After relogging in to Aaron's account, he no longer has access to the `Control Panel`, and the `Desktop Wallpaper` is black

<img width="955" height="440" alt="image" src="https://github.com/user-attachments/assets/e3d095c1-1196-4230-8792-2b587600f570" />

This verifies that the appropriate GPOs have been applied. To check if the password policy and PowerShell script has been applied, I will demonstrate with `Alan Daniel's` account

<img width="251" height="344" alt="image" src="https://github.com/user-attachments/assets/a0be9561-4585-4989-bcc0-e275af6f4a65" />

Alan logs in with his temporary password `NexusEmp2026!`

<img width="927" height="404" alt="image" src="https://github.com/user-attachments/assets/acc63219-5fcc-4f91-b5fd-ed5f6a43d59c" />

Alan is then told to change his password

<img width="766" height="366" alt="image" src="https://github.com/user-attachments/assets/be7e72ca-bfbd-41ce-b7f6-f26c5d9706f9" />

The password is set to `nexus_EMP2026@` for simplicity of the lab and to meet the minimum requirements of the GPO

<img width="587" height="356" alt="image" src="https://github.com/user-attachments/assets/47828876-13c9-47d3-bd41-0eed4a0c4262" />

Alan's login shows the same restrictions

<img width="956" height="431" alt="image" src="https://github.com/user-attachments/assets/579a0375-10ac-4e86-8369-dac10136aad3" />

To test the `Account Lockout` Policy, I tested it on Aaron's account

<img width="941" height="405" alt="image" src="https://github.com/user-attachments/assets/008af83f-7b76-414b-993e-949640071aa6" />

I mis-inputted the password 5 times, and the lockout timer began

<img width="861" height="368" alt="image" src="https://github.com/user-attachments/assets/644a3e0c-f8f5-4c59-ab72-65a51549ecc8" />

All GPO Restrictions have been implemented for the `Standard Employees` of `Nexus Enterprise`

### ENTERPRISE SCENARIOS, USER CASES, & SUPPORT TICKETS

The rest of Phase 4 will now be a list of working through scenarios that could happen in Corporate, user cases, and support tickets to demonstrate my competency and proficiency in not only `Windows Active Directory`, but in an `Enterprise Server`. They will be broken down into the following Categories:

- Tier 1 Help-Desk
- Tier 2 Help-Desk/System Administration
- Capstones for Senior Help-Desk/System Administration

### TIER 1: JUNIOR HELP DESK SCENARIOS

### SCENARIO 1: ACCOUNT LOCKOUT, PASSWORD RESET & POLICY ENFORCEMENT

**SCENARIO:** ***An active employee's domain account has been locked out after multiple failed login attempts following a mandatory company-wide password expiration cycle. The user is unable to access their workstation and requires an administrative password reset, unlock, and immediate policy enforcement to align with enterprise security standard GPO_PasswordComplex on the nexus.local domain controller.***

**USER CASE:** ***Alexander Alvarado, a staff member in the Finance department, is calling the help desk on a Monday morning. He reports that his old password (NexusEmp2026!) is no longer being accepted by the system, and his account is now locked out. He needs to log in immediately to process end-of-month financial reports but is confused by the complexity prompts.***

<img width="929" height="400" alt="image" src="https://github.com/user-attachments/assets/2acb12d7-d6b0-4265-b390-79e5a509b266" />

<img width="725" height="322" alt="image" src="https://github.com/user-attachments/assets/cfc38416-9be8-44e9-9a09-54513621cc69" />

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-08942                                  PRIORITY: Medium
STATUS: OPEN                                               CATEGORY: Identity Mgmt
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Active Directory

====================================================================================

SUBJECT: User Account Locked Out / Password Expiration Override Required

DESCRIPTION:
User 'Alexander Alvarado' (sAMAccountName: aalvarado) reports a total login block on 
workstation FIN-WS-042. User states he attempted to use his previous password 
'NexusEmp2026!' multiple times, triggering an account lockout. 

Investigation confirms the account reached the 5-attempt threshold defined by the 
Default Domain Policy GPO. Furthermore, the account is flagged for mandatory 
password expiration. Tier 1 technician must manually unlock the account, set a 
temporary temporary string, and enforce a mandatory change at next logon to transition 
the user to the new complex standard: 'nexus_EMP2026@'.

CONSTRAINTS:
- Must maintain Active Directory account integrity.
- Account lockout flag must be cleared before the user attempts a new login.
- Must ensure alignment with complexity requirements (uppercase, lowercase, 
  numbers, and special characters).
  
==========================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>

  1. On <code> DC-01 </code>, opened up <code> Active Directory Users and Computers </code> <br> <br> <img width="957" height="419" alt="image" src="https://github.com/user-attachments/assets/34d106a3-276c-41b6-a4b0-6f4a8126e9cc" />
 <br>
  2. Went to <code> nexus.local > USA > Users > Finance </code> and found <code> Alexander Alvarado's User Profile </code> <br> <br> <img width="528" height="327" alt="image" src="https://github.com/user-attachments/assets/742e351b-b154-42bd-aabc-9cafc73be439" />
 <br>
  3. Right-clicked and went to <code> Properties </code> <br> <br> <img width="260" height="334" alt="image" src="https://github.com/user-attachments/assets/e9aad78e-cac8-4260-ab7c-b2a86abce6f8" />
 <br>
  4. Went to <code> Account </code> <br> <br> <img width="262" height="340" alt="image" src="https://github.com/user-attachments/assets/5d6d4999-c246-4f48-8798-f1d34254ddd1" />
 <br>
  5. Clicked on <code> Unlock account. This account is currently locket out on this Active Directory Domain Controller </code> and hit <code> Apply </code> <br> <br> <img width="259" height="339" alt="image" src="https://github.com/user-attachments/assets/ec28bf0f-d460-4201-916c-aa50df5877a1" />
 <br>
  6. Checked <code> User must change password at next logon </code> and hit <code> Apply </code> <br> <br> <img width="263" height="341" alt="image" src="https://github.com/user-attachments/assets/b09a6d2f-922c-4eb0-ae74-d8f5106d4314" />
 <br>
  7. Right clicked on <code> Alexander Alvarado's User Name </code> and hit <code> Reset Password </code>. Then changed the temporary password to <code> NEXUSEMP2026!a </code> to make it simple to remember and since it will be changed <br> <br> <img width="518" height="340" alt="image" src="https://github.com/user-attachments/assets/be338e2f-6151-487a-93ad-8c32f93cf50b" />
 <br>
  Alexander's user profile has been unlocked and the password has been changed <br> <br> <img width="527" height="340" alt="image" src="https://github.com/user-attachments/assets/7359c08a-e1f5-4a4c-8f20-692d7a79eb4b" /> <br>
</details>

### VERIFICATION

*Alexander Alvarado is now instructed to login into his account. He is prompted to enter a new password*

<img width="937" height="375" alt="image" src="https://github.com/user-attachments/assets/4c8e676b-536f-4cee-ae81-37f1ba28edc0" />

*He then changes to his new password, which for this scenario is `NEWPASSWORD_Example`*

<img width="936" height="396" alt="image" src="https://github.com/user-attachments/assets/b029746a-0db8-42e9-aafb-892f594ae929" />

*The password change is successful*

<img width="946" height="383" alt="image" src="https://github.com/user-attachments/assets/4fdf3980-672a-4867-a4e2-e7a23080c620" />

*Alexander now has access to his account once more*

### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-08942                                  PRIORITY: Medium
STATUS: CLOSED                                             CATEGORY: Identity Mgmt
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Active Directory

====================================================================================

### SCENARIO 2: USER IDENTITY PROFILE MODIFICATIONS

**SCENARIO:** ***An employee has recently received a regional promotion and transitioned to a new corporate department. To maintain data integrity across the enterprise network and keep the global address list (GAL) accurate, a help desk technician must manually update stale corporate attributes within the active user object using the Active Directory Users and Computers (ADUC) console.***

**USER CASE:** ***• Aaron English, an employee originally hired as a staff assistant, has been promoted to a senior role within the Finance department. He submits a ticket requesting that his job title, department label, and corporate office telephone extension be modified to match his new position so that internal routing, email signatures, and department-specific resource allocations sync correctly across the domain.***

**SUPPORT TICKET**

================================================================================

TICKET ID: INC-2026-09104                                  PRIORITY: Low
STATUS: OPEN                                               CATEGORY: Directory Ops
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Active Directory

================================================================================

SUBJECT: Modify Stale User Account Attributes - Roster Sync Required

DESCRIPTION:
User 'Aaron English' (sAMAccountName: aenglish) requires immediate profile 
attribute modifications following a recent internal promotion and departmental 
transfer. 

The technician must locate the user object and update his corporate record to 
reflect his new job title, new department designation, and current office contact details. 
These updates are essential for maintaining accurate group memberships and directory-driven 
identity properties across the enterprise.

CONSTRAINTS:
- Modifications must follow the corporate standard naming convention for labels.
- Changes must be applied directly to the active production user object.
- The original user security identifier (SID) and logon name must remain untouched.

================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>
  1. Opened up <code> Active Directory Users and Computers </code> <br> <br> <img width="953" height="416" alt="image" src="https://github.com/user-attachments/assets/f374dc7b-96d1-490c-a116-617af3ddefc6" />
 <br>
  2. Went to <code> nexus.local > Standard Employees </code> and found <code> Aaron English's User Profile </code> <br> <br> <img width="534" height="338" alt="image" src="https://github.com/user-attachments/assets/b4611619-a2c5-4467-886a-813c33a903f1" />
 <br>
  3. Right-clicked and went to <code> Properties </code> <br> <br> <img width="260" height="347" alt="image" src="https://github.com/user-attachments/assets/0d409cda-4088-4c31-8c20-94e55110ee43" />
 <br>
  4. Added <code> Aaron's new office number, 123-329-1632 </code> and hit <code> Apply </code> <br> <br> <img width="257" height="335" alt="image" src="https://github.com/user-attachments/assets/ebf57047-0b7e-42e1-af32-0a4eb18bbe8f" />
 <br>
  5. Went to <code> Organization </code>, changed the <code> Job Title </code> to <code> Senior Corporate Tax Analyst </code>, and verified the <code> Department </code> is <code> Finance </code>, and verified the <code> Company </code> is <code> Nexus </code>; then hit <code> Apply </code> <br> <br> <img width="265" height="337" alt="image" src="https://github.com/user-attachments/assets/19f19d6c-308e-4e57-ba52-5ebbfad07aa2" />
 <br>
  Aaron's information has now been successfully changed
</details>

### VERIFICATION

*To verify that `Aaron English's` information has been successfully changed, the following command is run on PowerShell:*

```powershell
Get-ADUser aenglish -Properties Title, Department -Server ActiveDirectory-DC01
```

*`Aaron's` information is confirmed to show that his `Title` is `Senior Corporate Tax Analyst` and his `Department` is `Finance`

<img width="556" height="326" alt="image" src="https://github.com/user-attachments/assets/bf1a7207-bcf1-487a-b6ec-f346ea4f7930" />

### SUPPORT TICKET CLOSED

================================================================================

TICKET ID: INC-2026-09104                                  PRIORITY: Low
STATUS: CLOSED                                             CATEGORY: Directory Ops
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Active Directory

================================================================================

### SCENARIO 3: WORKSTATION DOMAIN JOIN FAILURE

**SCENARIO:** ***• A corporate workstation has lost its security channel trust relationship with the domain controller, rendering domain users unable to log into the machine. One of the IT Staff accidentally made a mistake in the configurations. The technician must diagnose the client network infrastructure, resolve an incorrect DNS assignment causing name resolution failure, and re-establish the domain trust framework.***

**USER CASE:** ***Alexander Alvarado, • an end-user who recently had his account issues resolved, attempts to log into a department workstation `(Client01)`. However, the workstation is only showing `CLIENT-01` on the login screen and is completely missing the network domain sign-in options, preventing him from accessing his employee account or files.

<img width="904" height="402" alt="image" src="https://github.com/user-attachments/assets/7581db86-54b7-4a03-afb7-584ebf53e6d4" />

<img width="937" height="404" alt="image" src="https://github.com/user-attachments/assets/8d493777-735e-4f34-8c92-7b38659110cb" />

**SUPPORT TICKET**

================================================================================

TICKET ID: INC-2026-09255                                  PRIORITY: High
STATUS: OPEN                                               CATEGORY: Network / Trust
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Windows Client OS

================================================================================

SUBJECT: Local Hostname Lockout / Lost Domain Trust Channel on Client01

DESCRIPTION:
Workstation 'Client01' has severed its secure machine channel trust with 
'ActiveDirectory-DC01'. The login interface has reverted to local-only 
authentication ('CLIENT-01'), making domain login interfaces completely unavailable 
for users like Alexander Alvarado.

Root-cause analysis confirms an incorrect Preferred DNS entry ('8.8.8.8') broke 
internal name resolution, causing the domain machine account password to go stale 
and break trust. The technician must log in locally, correct the IP properties, and 
rejoin the machine to the 'nexus.local' active directory structure.

CONSTRAINTS:
- Must log back into the original administrator for CLIENT-01.
- Preferred DNS must be strictly pointed back to the internal DC IP address.
- Active Directory computer object records must be refreshed cleanly.

================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>
  1. Logged into <code> CLIENT-01 </code> using the default login before the domain join <br> <br> <img width="951" height="392" alt="image" src="https://github.com/user-attachments/assets/2236990c-09e7-4001-96b0-9732874b8278" />
  <br> <br> <img width="953" height="416" alt="image" src="https://github.com/user-attachments/assets/b5da3357-37ba-4c3e-a9cf-00910862211e" />
 <br>
  2. Went to <code> Network Connections </code> <br> <br> <img width="569" height="307" alt="image" src="https://github.com/user-attachments/assets/a566422b-44b2-45f3-b6d4-2b5aaf016b74" />
 <br>
  3. Right-clicked and went to <code> Properties > Internet Protocol Version 4 (TCP/IPv4) </code> <br> <br> <img width="560" height="305" alt="image" src="https://github.com/user-attachments/assets/26d0444e-ae9c-4f0c-b5b8-298dcae39e3a" />
 <br>

  It appears that when one of the IT staff was doing some configurations, one of the Junior IT Staff accidentally misconfigured the DNS to be Google's public DNS. Since there is no Internet connection, the domain join has been lost <br> <br>

  4. Fixed the bad DNS by typing into the proper DNS for <code> DC-01 </code> which is <code> 192.168.10.10 </code> <br> <br> <img width="656" height="396" alt="image" src="https://github.com/user-attachments/assets/d324c471-68a1-4e40-90e9-0f113994b451" />
 <br>
  5. Went to <code> Command Prompt </code> and used the command <code> ipconfig /flushdns </code> to force the new DNS into effect <br> <br> <img width="557" height="310" alt="image" src="https://github.com/user-attachments/assets/32543f69-dec5-4a03-9361-29fbcf167141" />
 <br>
  6. Used the command <code> nslookup nexus.local </code> to verify the domain controller and server are visible <br> <br> <img width="554" height="317" alt="image" src="https://github.com/user-attachments/assets/10d6e0df-a2ed-450c-92b2-a2b10595e0e0" />
 <br>
  7. Pressed <code> Windows + R </code> to open <code> Run </code>, then typed <code> sysdm.cpl </code> to open <code> System Properties </code> <br> <br> <img width="210" height="247" alt="image" src="https://github.com/user-attachments/assets/9dc4369b-6402-4682-81a7-136c402a6f4e" />
 <br>

 The domain needs to be rejoined <br> <br>

  8. Hit <code> change </code> then typed in <code> nexus.local </code> <br> <br> <img width="480" height="305" alt="image" src="https://github.com/user-attachments/assets/346e1b41-3685-48b4-b64e-f6542dd46079" />
 <br>
  9. Entered the login for <code> DC-01 Administrator's login </code>. <br> <br>

  The computer is now back onto the domain <br> <br> <img width="455" height="304" alt="image" src="https://github.com/user-attachments/assets/c2bd9544-ff52-4b89-88a0-ec28b04eb5a5" />
  <br>
</details>

### VERIFICATION

*To verify that `CLIENT-01` is back on the network, `DC-01` should show the Client Workstation in `Active Directory Users and Computers` under `Computers`

<img width="815" height="427" alt="image" src="https://github.com/user-attachments/assets/6725be2b-5c7b-4f0e-a369-26abc987fd6a" />

*Alexander is then instructed to attempt to log back into his employee account*

<img width="932" height="402" alt="image" src="https://github.com/user-attachments/assets/aa140eac-6d15-4c1d-a579-1056804181f2" />

*Alexander has successfully logged back into his account*

<img width="956" height="422" alt="image" src="https://github.com/user-attachments/assets/8848cfeb-250a-4e57-b377-18a09a840abc" />

### SUPPORT TICKET CLOSED

================================================================================

TICKET ID: INC-2026-09255                                  PRIORITY: High
STATUS: CLOSED                                             CATEGORY: Network / Trust
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Windows Client OS

================================================================================

### SCENARIO 4: NETWORK CONNECTIVITY & STALE NAME RESOLUTION TROUBLESHOOTING

**SCENARIO:** ***A standard domain user workstation node is encountering connection drops, slow resource access, and domain directory lookup failures following an administrative IP schema modification or network migration. The technician must interface with the host terminal to clear out stale volatile network caches, verify physical data transit routing via live packet tracing, and validate forward name resolution capabilities directly against the target domain authority database.***

**USER CASE:** ***Aaron English, a Tax Specialist in the Finance department, reports that he cannot consistently reach centralized files or shared assets from his workstation Client01. He notes that network resource paths are returning timeout errors after recent network restructuring. He needs immediate connectivity restored to resume critical fiscal ledger audits.***

<img width="1553" height="672" alt="image" src="https://github.com/user-attachments/assets/68c3b944-5ffe-41fd-8c07-cf3962d07195" />


**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-09104                                  PRIORITY: Low
STATUS: OPEN                                               CATEGORY: Network Ops
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Windows Terminal

====================================================================================

SUBJECT: Local Cache & Name Resolution Clears Required on Client01 Workstation

DESCRIPTION:

Standard user 'Aaron English' (sAMAccountName: aenglish) reports total connection
timeouts and resource path resolution failures on workstation Client01. The client
node is holding onto stale routing references in its volatile local cache following
recent subnet changes within the isolated VMnet2 lab perimeter.

A Tier 1 technician must access the command line interface on Client01, flush the
obsolete local resolver tables, run diagnostic utilities to test Layer-3 data loops,
and verify successful forward name translation to restore seamless communication boundaries
with the nexus.local domain controller.

CONSTRAINTS:

• Remediation commands must be executed locally within the Client01 workstation shell.
• Must verify a 0% packet loss threshold to confirm absolute structural transit health.
• Forward hostname queries must map accurately back to the core database authority IP:
'192.168.10.10'.

====================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>

  1. Logged into the administrator <br> <br> <img width="956" height="409" alt="image" src="https://github.com/user-attachments/assets/981447e5-05aa-447d-8330-7b288a4b646a" />
 <br>
  2. Opened up <code> Network Connections </code> <br> <br> <img width="561" height="305" alt="image" src="https://github.com/user-attachments/assets/479728fa-9c15-486b-aada-79b4ef05c97e" />
 <br>
  3. Verified that the <code> DNS Server Address </code> is <code> 192.168.10.10 </code> <br> <br> <img width="552" height="315" alt="image" src="https://github.com/user-attachments/assets/00b63b43-89ca-4a1e-b955-8d0abcb25d8c" />
 <br>
  4. Opened up <code> Command Prompt </code> and typed the command <code> ipconfig /flushdns </code> to reset the DNS back to normal <br> <br> <img width="557" height="314" alt="image" src="https://github.com/user-attachments/assets/cc147abc-ba29-4cc5-a7c9-bb3eb38a3c8f" />
 <br>
</details>

### VERIFICATION

*The IT Staff verified that network connections were normal by using `nslookup nexus.local`*

<img width="557" height="313" alt="image" src="https://github.com/user-attachments/assets/f36d3cfd-2240-45c2-b8a3-0d8759b9e634" />

*Afterwards, `Aaron English` was instructed to try and access his centralized files and shared assets. He was successful in accessing them*

<img width="1539" height="672" alt="image" src="https://github.com/user-attachments/assets/7cdaca09-e703-40a5-ba75-9cfdaf25820b" />

### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-09104                                  PRIORITY: Low
STATUS: CLOSED                                             CATEGORY: Network Ops
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Windows Terminal

====================================================================================

### SCENARIO 4: MAPPING A NETWORK DRIVE (USER PROFILE INFRASTRUCTURE)

**SCENARIO:** ***An organization requires a centralized, scalable methodology for provisioning department shared folders to corporate personnel without manual endpoint configuration. The systems administrator must configure automated network storage paths directly within the centralized directory database authority. This ensures that whenever a domain user initializes an authorized workstation session, the desktop environment automatically mounts the specified target shared volume based on their security group policy profile constraints.***

**USER CASE:** ***Aaron English, the Tax Specialist in the Finance division, requires a dedicated, uniform file storage environment that follows his domain identity context. The directory administrator must configure his explicit domain user account settings on Active Directory-DC01 so that his profile dynamically provisions the secure corporate ledger repository (\ActiveDirectory-DC01\FinanceShare) as logical volume drive letter 'F:' upon initialization of any endpoint node like Client01.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-09431                                  PRIORITY: Medium
STATUS: OPEN                                               CATEGORY: Storage Ops
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Active Directory

====================================================================================

SUBJECT: Centralized Network Drive Profile Mapping for Finance Account Profile

DESCRIPTION:

Finance user 'Aaron English' (sAMAccountName: aenglish) requires a persistent, server-side
home folder or network drive path mapping to access secure department ledger data.
To maintain centralized management, this deployment must not be manually executed via
individual client workspace GUI screens.

The technician must connect directly to the primary domain controller (ActiveDirectory-DC01),
modify the target user's object attributes within the directory tree, and bind the path
\\ActiveDirectory-DC01\FinanceShare natively to logical letter assignment 'F:'. This will
guarantee uniform resource path loading during network profile synchronization.

CONSTRAINTS:

• Profile adjustments must be executed directly from the ActiveDirectory-DC01 console interface.
• Configuration must be mapped within the standard object profile attributes block.
• Must explicitly assign the 'F:' drive letter to enforce department ledger standards.

====================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>
  1. Logged into <code> DC-01 </code>, went to the <code> C: Drive </code> and made a new folder called <code> FinanceShare </code> <br> <br> <img width="707" height="385" alt="image" src="https://github.com/user-attachments/assets/f1d70d02-c063-4dcc-8f0c-d7218e697c25" />
 <br>
  2. Right-clicked <code> FinanceSharing </code> and went to <code> Properties > Sharing </code> <br> <br> <img width="691" height="365" alt="image" src="https://github.com/user-attachments/assets/e0898881-4a62-4ecc-8af8-3663975caa02" />
 <br>
  3. Clicked <code> Advanced Sharing </code> and checked <code> Share this folder </code> <br> <br> <img width="402" height="309" alt="image" src="https://github.com/user-attachments/assets/0d1a64df-3e5a-48d6-a3d5-dcf4d39195e2" />
 <br>
  4. Clicked on <code> Permissions </code> and removed <code> Everyone </code> from <code> Group or user names </code> <br> <br> <img width="447" height="319" alt="image" src="https://github.com/user-attachments/assets/645818f1-3a62-418d-9381-e3172a56d0d9" />
 <br>
  5.  Clicked on <code> Add </code>, ensured the group <code> USA_Finance </code> had been created with <code> Aaron English </code> in it, and added him to <code> Permissions </code> <br> <br> <img width="599" height="385" alt="image" src="https://github.com/user-attachments/assets/3f81c60a-e0f9-422e-9369-d07651d19809" />
 <br>
  6. Gave <code> Full Control </code> to <code> Aaron </code> and clicked <code> Apply </code> <br> <br> <img width="488" height="312" alt="image" src="https://github.com/user-attachments/assets/b2010d1a-6704-4fd6-a137-09072f0e258b" />
 <br>
  7. Went to <code> Security > Edit </code> and allowed <code> Full Control </code> for <code> USA_Finance </code> while denying everything for <code> Nexus Users </code> <br> <br> <img width="709" height="374" alt="image" src="https://github.com/user-attachments/assets/746221c5-3374-4655-a8ed-ab0f9b9bb2b5" />
 <br>
  8. Opened <code> Active Directory Users and Computers </code> <br> <br> <img width="953" height="418" alt="image" src="https://github.com/user-attachments/assets/bb2ec8df-9a98-4852-ae56-24e23582ea24" />
 <br>
  9. Went to <code> nexus.local > Nexus Enterprise > USA > Users > Finance </code> and located <code> Aaron English </code> <br> <br> <img width="542" height="342" alt="image" src="https://github.com/user-attachments/assets/3822e2b2-7b06-46c1-ae11-a609a904a47e" />
 <br>
  10. Right-clicked on <code> Aaron English </code>, and went to <code> Properties > Profile </code> <br> <br> <img width="257" height="340" alt="image" src="https://github.com/user-attachments/assets/5e173263-08f9-437e-9e97-6524262ff511" />
 <br>
  11. Connected the mapped folder <code> FinanceShare </code> to the <code> F: Drive </code> under <code> \\ActiveDirectory-DC01\FinanceShare </code> <br> <br> <img width="269" height="353" alt="image" src="https://github.com/user-attachments/assets/8eac681e-83d2-4a2a-b003-7e17c7145c94" />
 <br>
  The mapped folder <code> FinanceShare </code> has now been mapped to <code> Aaron English's User Profile </code>
</details>

### VERIFICATION

*`Aaron English` is now instructed to log into his account to verify he now has access to the mapped drive. As he logs on, he can see the mapped drive `FinanceShare` with his shared files and assets*

<img width="955" height="419" alt="image" src="https://github.com/user-attachments/assets/bea36f86-1aca-4f90-a253-07e6a72c7f72" />

*The mapped drive also has all of `Aaron's shared files and assets`*

<img width="1545" height="672" alt="image" src="https://github.com/user-attachments/assets/581f58b2-806b-4267-8459-e4f7afaf4389" />

### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-09431                                  PRIORITY: Medium
STATUS: CLOSED                                               CATEGORY: Storage Ops
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Active Directory

====================================================================================

### SCENARIO 5: DEPLOYING RESTRICTIVE INTERN ACCESS PERMISSIONS

**SCENARIO:** ***An organization must provision a secure departmental storage container while onboarding temporary or junior personnel under strict security constraints. The administrator must implement a targeted permission structure that satisfies audit guidelines for lower-clearance roles. The deployment must allow the junior user to connect to the departmental root network resource and execute read-only actions, while explicitly stripping away all modification, document addition, directory creation, or file deletion capabilities to maintain structural data integrity.***

**USER CASE:** ***A newly hired Marketing Intern, Rebecca Cooper, requires access to the centralized production asset repository on the primary server (\\ActiveDirectory-DC01\Nexus_Shares\Marketing). The junior employee needs to map and open this shared folder space to review promotional guidelines and graphics templates. However, to mitigate the risk of accidental data deletion or unauthorized file manipulation, the technician must apply granular filesystem constraints to block any modification actions completely.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-09752                                  PRIORITY: Medium
STATUS: OPEN                                               CATEGORY: Identity Mgmt
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Access Control

====================================================================================

SUBJECT: Deploy Restrictive Read-Only Permissions for Marketing Intern Profile

DESCRIPTION:

The Marketing department requires immediate file system access provisioning for their newly
onboarded intern account, Rebecca Cooper. The user requires a direct connection to the existing departmental
root directory resource path located at \\ActiveDirectory-DC01\Nexus_Shares\Marketing.
To comply with the principle of least privilege, this profile must be strictly bound by
read-only operations. 

A technician must connect to ActiveDirectory-DC01, modify the
security descriptors on the file system folder, and ensure the account can cleanly list
and copy existing materials but remains completely unauthorized to write new assets, append
data, or execute file deletions.

CONSTRAINTS:

• Security modifications must be applied at the filesystem layer on ActiveDirectory-DC01.
• The intern profile must have zero administrative overhead or structural overwrite access.
• Must prevent all variants of file modification and deletion within the target branch.

====================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>
  1. Logged into <code> DC-01 </code> and went to <code> C: > Nexus_Shares > Marketing </code> <br> <br> <img width="719" height="397" alt="image" src="https://github.com/user-attachments/assets/674772e3-4871-4e7e-86cd-fd9dfb84505b" />
 <br>
  2. Right-clicked <code> Marketing </code> and went to <code> Security </code> <br> <br> <img width="274" height="317" alt="image" src="https://github.com/user-attachments/assets/cc02b726-e2bf-43fa-8971-e85244bf5e12" />
 <br>
  3. Clicked <code> Advanced Security Settings > Disable Inheritance > Convert inherited permissions into explicit permissions on this object </code> <br> <br> <img width="611" height="341" alt="image" src="https://github.com/user-attachments/assets/029cd9fc-f820-4b76-a7a7-bec1265ab3f1" />
 <br>
  4. Clicked <code> Security > Edit > Add </code> and added the new intern, <code> Rebecca Cooper </code> to the <code> ACL list </code> <br> <br> <img width="499" height="316" alt="image" src="https://github.com/user-attachments/assets/dbce24b3-0df3-4c5f-b178-61aa814ea3b4" />
 <br>
  5. Ensured <code> Rebecca Cooper </code> can only do the following: <code> Read, List folder contents, and Read & Execute </code> <br> <br> <img width="244" height="281" alt="image" src="https://github.com/user-attachments/assets/cf5bea3d-a5bd-4528-bb8c-f2854bbfca61" />
 <br>
  Rebecca Cooper now has permissions set up for the <code> Marketing </code> folder
</details>

### VERIFICATION

*`Rebecca Cooper` is instructed to log onto her new account, change her password for the first time, and ensure she can successfully log in*

<img width="957" height="421" alt="image" src="https://github.com/user-attachments/assets/f14670b7-7e43-4bc7-9cc6-dc705c6b4b30" />

*`Rebecca` is able to see the `Marketing` mapped folder in her new account*

<img width="950" height="413" alt="image" src="https://github.com/user-attachments/assets/b689d794-b2e9-4c39-8b39-1b273908af7e" />

*However, she cannot delete or write any files*

<img width="509" height="218" alt="image" src="https://github.com/user-attachments/assets/df18537b-0c66-4271-9852-3a9813a3a995" />

### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-09752                                  PRIORITY: Medium
STATUS: CLOSED                                             CATEGORY: Identity Mgmt
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Access Control

======================================================================================

### SCENARIO 6: AUTOMATED PRINTER DEPLOYMENT VIA GROUP POLICY

**SCENARIO:** ***An enterprise environment requires a centralized, automated method to provision corporate network hardware to end-user workstations without requiring manual driver installations or local workstation interventions. The systems administrator must configure a centralized deployment policy within the Active Directory database tree. This setup ensures that when any authorized standard employee initializes a domain desktop session, the operating system background processes automatically map the target department office hardware based on their logical group assignment.***

**USER CASE:** ***Standard employees across the corporate office floor require immediate, uninhibited access to the newly deployed central multi-function office printer (\\ActiveDirectory-DC01\HQ-Office-Printer). Rather than sending a Tier 1 technician to manually map the network hardware and install print drivers on every individual machine, the administrator must deploy a Group Policy Object (GPO) to push the printer connection automatically to all standard employees logging into Client01.***

**SUPPORT TICKET**

===============================================================================================

TICKET ID: INC-2026-10115                                  PRIORITY: Medium
STATUS: OPEN                                               CATEGORY: Group Policy
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Active Directory

===============================================================================================

SUBJECT: Automated Network Printer Deployment via Group Policy for Standard Employees

DESCRIPTION:

Operations has deployed a new high-capacity office printer asset on the corporate floor.
To maintain uniform endpoint deployment standards, this hardware must not be manually
mapped via individual local client control panel configurations.

A technician must connect to the primary domain controller (ActiveDirectory-DC01), ensure
the print device is shared correctly across the local sandbox subnet, and engineer a targeted
Group Policy Object (GPO). The policy must be linked directly to the standard workforce
Organizational Unit to automatically push the print path \\ActiveDirectory-DC01\HQ-Office-Printer
to the user space during network profile initialization.

CONSTRAINTS:

• The deployment policy must be constructed and linked directly from the server console on DC01.
• The print device mapping must target the user configuration space to ensure it follows the employee.
• Must execute silently in the background without requiring local workstation administrative elevation.

=======================================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>
  1. Logged into <code> DC-01 </code> and installed the <code> Print Server </code> Roles into the server <br> <br> <img width="953" height="419" alt="image" src="https://github.com/user-attachments/assets/8c008903-d8e9-4cef-a6a6-ed1f35d4e68b" />
 <br>
  2. Opened up <code> Print Management </code> <br> <br> <img width="588" height="395" alt="image" src="https://github.com/user-attachments/assets/60849b8d-2588-4ea2-b7ac-69c36600a82e" />
 <br> 
  3. Went to <code> Print Servers > ACTIVEDIRECTORY-DC01 </code>, right-clicked and clicked <code> Add Printer </code> <br> <br> <img width="605" height="386" alt="image" src="https://github.com/user-attachments/assets/a7091522-07f9-4406-b4cf-7ee125b3c7ea" />
 <br>
  4. on the <code> Network Printer Installation Wizard </code>, clicked on <code> Add a new printer </code> <br> <br> <img width="372" height="295" alt="image" src="https://github.com/user-attachments/assets/0d6bf47c-d76c-4eb5-bec8-7e718e580a17" />
 <br>
  5. Installed a generic baseline driver <code> Generic/Text only </code> <br> <br> <img width="361" height="290" alt="image" src="https://github.com/user-attachments/assets/203f5658-8655-4176-9e14-a5a688538b3b" />
 <br>
  6. Named the printer <code> HQ-Office-Printer </code> and clicked <code> Share this printer </code> <br> <br> <img width="362" height="290" alt="image" src="https://github.com/user-attachments/assets/7460ab4b-13d8-4883-bff2-686854bc8e9c" />
 <br>
  7. Finished the installation of the printer <br> <br> <img width="357" height="289" alt="image" src="https://github.com/user-attachments/assets/69b048be-aae2-4b93-8532-89144c0135d8" />
 <br>
  8. Opened up <code> Group Policy Management </code> and made a new GPO called <code> GPO_DEPLOY_HQ_PRINTER </code> <br> <br> <img width="954" height="393" alt="image" src="https://github.com/user-attachments/assets/80488cf0-307d-42dc-bf68-1197d8bbfc79" />
 <br>
  9. Right-clicked on the GPO and went to <code> User Configuration > Preferences > Control Panel Settings > Printers </code> <br> <br> <img width="499" height="356" alt="image" src="https://github.com/user-attachments/assets/18f689c2-1cfa-47fe-a1c8-7c0b9c23a24a" />
 <br>
  10. Right-clicked <code> New > Shared Printer </code> and typed in <code> \\ActiveDirectory-DC01\HQ-Office-Printer </code> in the <code> Share path </code>, chose <code> Update </code>, and checked <code> Set this as the default printer </code>, then hit <code> Apply </code> <br> <br> <img width="492" height="317" alt="image" src="https://github.com/user-attachments/assets/9a7f02c9-63fd-4f07-963d-47cb9078840c" />
 <br>
  11. Enforced the Group Policy on <code> Nexus Enterprise </code> <br> <br> <img width="953" height="387" alt="image" src="https://github.com/user-attachments/assets/af3e2495-f110-41be-a603-44d819b035bd" />
 <br>
  12. Forced a <code> Group Policy Update </code> on both <code> DC-01 </code> and <code> CLIENT-01 </code> <br> <br> <img width="952" height="413" alt="image" src="https://github.com/user-attachments/assets/6e91339b-422f-4425-89c8-ba5a020a5ed0" />
 <br> <br> <img width="956" height="413" alt="image" src="https://github.com/user-attachments/assets/f3127dc7-498c-4a6c-9faf-62af2d5cb989" />
 <br>
  The printer now has been shared with all employees
</details>

### VERIFICATION

*`Alexander Alvarado` is instructed to login to his account and to try to see if he has access to the new printer. He successfully is able to find the printer for a test*

<img width="1539" height="672" alt="image" src="https://github.com/user-attachments/assets/770c63f2-df6f-4cdb-8829-732cce06b279" />

### SUPPORT TICKET CLOSED

===============================================================================================

TICKET ID: INC-2026-10115                                  PRIORITY: Medium
STATUS: CLOSED                                             CATEGORY: Group Policy
ASSIGNED TO: Tier 1 Help Desk                              SYSTEM: Active Directory

===============================================================================================

### END OF TIER 1 SCENARIOS

### TIER 2: JUNIOR SYSTEM ADMINISTRATOR SCENARIOS

The following scenarios will be enactments of situations that may arise and need a `Tier 2`, or `Junior System Administrator` to handle these issues, user cases, and support tickets

### SCENARIO 7: STANDARD EMPLOYEE OFFBOARDING (SCHEDULED DEPARTURE)

**SCENARIO:** ***When a corporate employee completes a scheduled departure from the organization, the systems administrator must execute a standardized offboarding protocol to secure enterprise resources while maintaining audit integrity. Rather than deleting the user object outright—which destroys historical SID mappings and file ownership metadata—the administrator must revoke authentication capabilities, scramble the credential string, strip department security group memberships, document the lifecycle change, and relocate the object into a dedicated isolation container.***

**USER CASE:** ***Human Resources has submitted a standard lifecycle offboarding request for Joshua Allen, an Account Executive in the USA Sales division, following his scheduled departure date. The Tier 2 administrator must connect to Active Directory-DC01, neutralize the account's ability to authenticate across the nexus.local domain, remove all elevated or departmental security access tokens, and transfer the profile object into a dedicated Disabled Users Organizational Unit.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-10489                                  PRIORITY: Medium
STATUS: OPEN                                               CATEGORY: Identity Lifecycle
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Active Directory

====================================================================================

SUBJECT: Standard Offboarding Protocol - Account Neutralization & OU Relocation

DESCRIPTION:

Human Resources has submitted a scheduled departure notice for user 'Joshua Allen'
(sAMAccountName: jallen), effective immediately at the close of business.
To maintain strict enterprise security compliance and preserve historical audit
trails, the account object must not be deleted. A Tier 2 System Administrator must
access Active Directory Users and Computers (ADUC) on ActiveDirectory-DC01,
immediately disable the account, rotate the password to a randomized complex string,
strip all departmental security group memberships, append an offboarding note to the
description attribute, and migrate the object to the isolated Disabled Users OU.

CONSTRAINTS:

• Account object must remain intact in the directory for future audit compliance.
• All non-default security group memberships must be completely revoked.
• Object must be physically relocated out of the active Standard Employees OU to
prevent unnecessary Group Policy processing.

====================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>
  1. Logged into <code> DC-01 </code> and went to <code> Active Directory Local Users and Accounts </code> <br> <br> <img width="955" height="389" alt="image" src="https://github.com/user-attachments/assets/577b5763-4e3e-4831-aba5-ca37e8ee71f0" />
 <br>
  2. Navigated to <code> Nexus.local > Standard Employees </code> and looked for <code> Joshua Allen </code> <br> <br> <img width="533" height="336" alt="image" src="https://github.com/user-attachments/assets/7f0b6f6c-688d-4925-bd0d-5dee9f6635af" />
 <br>
  3. Right-clicked on <code> Joshua Allen's User Account </code> and clicked <code> Reset Password </code> while resetting the password to <code> Offboarding#9921 </code> <br> <br> <img width="541" height="335" alt="image" src="https://github.com/user-attachments/assets/f6a6f14a-7dcc-4bc2-901c-460493341914" />
 <br>
  4. Right-clicked <code> Joshua Allen </code> and clicked <code> Disable Account </code> <br> <br> <img width="547" height="353" alt="image" src="https://github.com/user-attachments/assets/af66b1ff-e127-498a-83f2-eb0e4670b51f" />
 <br>
  5. Right-clicked <code> Joshua Allen </code> and clicked <code> Properties > General </code>, then updated <code> Description </code> as <code> "Disabled per HR Offboarding Ticket INC-2026-10489 - 11/13/2026" </code> <br> <br> <img width="271" height="347" alt="image" src="https://github.com/user-attachments/assets/15ce77ba-3dcb-4612-965c-462f779c6659" />
 <br>
  6. Went to <code> Member of </code> and verified that no other groups are associated with <code> Joshua Allen </code> <br> <br> <img width="256" height="333" alt="image" src="https://github.com/user-attachments/assets/61ba0ef6-3e82-4a2f-a3cf-bfa303f66bdf" />
 <br>
  7. Created a new <code> Organizational Unit </code> called <code> Resigned Users </code> <br> <br> <img width="521" height="341" alt="image" src="https://github.com/user-attachments/assets/29d381d6-b310-4a53-b463-bc3c1d7a8bf9" />
 <br>
  8. Moved <code> Joshua Allen </code> to <code> Resigned Users </code> <br> <br> <img width="674" height="302" alt="image" src="https://github.com/user-attachments/assets/2f6db801-a024-4a60-9681-b20692aabd6f" />
 <br>
  <code> Joshua Allen </code>'s account has now been removed and moved into the appropriate OU 
</details>

### VERIFICATION

*The IT Staff was asked to verify that the User Account of `Joshua Allen` has been disabled and moved to the appropriate OU*

<img width="674" height="302" alt="image" src="https://github.com/user-attachments/assets/3651e5ee-f254-4f7d-aac8-c5b2237258c0" />

*The second verification is to ensure that `Joshua Allen's User Account` has been disabled*

<img width="935" height="412" alt="image" src="https://github.com/user-attachments/assets/fefdcea5-19c2-4d39-8419-0ba26aff5c5e" />

<img width="931" height="408" alt="image" src="https://github.com/user-attachments/assets/2d97c6d6-00ed-4ea4-9d55-9f17db838f6f" />

*`Joshua Allen's User Account` has been successfully disabled past his resignation*

### SCENARIO 8: URGENT ACCESS REVOCATION & COMPROMISED ACCOUNT CONTAINMENT

**SCENARIO:** ***When an enterprise security monitoring alert detects unauthorized access or credential compromise on an active domain profile, the systems administrator must execute an immediate containment protocol. Unlike routine lifecycle offboarding, incident response requires rapid neutralization of active Kerberos authentication tickets, forced termination of live workstation sessions, and forensic verification of directory security logs to ensure the threat actor is completely evicted from the network.***

**USER CASE:** ***Security operations triggered a high-priority alert indicating suspicious authentication activity on the account of Billy Odom, a Payroll Specialist in the Asia Finance division. To prevent unauthorized access to sensitive payroll ledgers, the Tier 2 System Administrator must connect to Active Directory-DC01, immediately disable the compromised account, execute a double password scramble to invalidate cached authentication tokens, forcefully terminate Billy's active desktop session on Client01, and audit the Security Event Logs to verify complete containment.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-10512                                  PRIORITY: Critical
STATUS: OPEN                                               CATEGORY: Security Ops
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Active Directory

====================================================================================

SUBJECT: Urgent Access Revocation - Compromised Account Containment (Billy Odom)

DESCRIPTION:

Automated security monitoring has flagged anomalous logon behavior associated with
user 'Billy Odom' (sAMAccountName: bodom). Credential compromise is suspected, and
an active session is currently established on workstation Client01.
Because speed is critical to protect corporate financial data, a Tier 2 System
Administrator must immediately disable the bodom account, rotate the password twice
in rapid succession to purge cached password history and invalidate active Kerberos
tokens, remotely kill the live session on Client01, and inspect the Domain Controller
Security Event Logs (Event IDs 4725 and 4624/4740) to confirm complete isolation.

CONSTRAINTS:

• Containment actions must be executed immediately from ActiveDirectory-DC01.
• Password must be scrambled twice consecutively to flush NTLM/Kerberos token caches.
• Live workstation session must be forcefully terminated without waiting for user logoff.
• Containment must be forensically verified via Windows Event Viewer Security logs.

====================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>
  1. Logged into <code> DC-01 </code> and went to <code> Active Directory Users and Computers </code>
  2. Right clicked on <code> Billy Odom </code> and <code> Reset Password </code> to <code> Containment#1199 </code> <br> <br> <img width="530" height="346" alt="image" src="https://github.com/user-attachments/assets/3964835d-6dd3-48a2-b8a1-a84339aa5b84" />
 <br>
  3. Reset <code> Billy Odom's </code> password a second time to <code> Lockdown#2277 </code> in order to scramble the password <br> <br> <img width="551" height="365" alt="image" src="https://github.com/user-attachments/assets/3caf3140-8085-4ec8-913b-700ed66d9aeb" />
 <br>
  4. Right-clicked <code> Billy Odom </code> and clicked <code> Disable Account </code> <br> <br> <img width="545" height="339" alt="image" src="https://github.com/user-attachments/assets/cb21da8c-7650-4517-9a29-58ef0a4b81be" />
 <br>
  5. Went to <code> Properties > General </code> and wrote the description <code> "CONTAINED - Security Incident INC-2026-10512 - 11/13/2026" </code> <br> <br> <img width="950" height="385" alt="image" src="https://github.com/user-attachments/assets/f5404c3e-eaae-49b7-b587-03520a1aa6fa" />
 <br>
  6. Made an OU called <code> Hacked Users </code> and moved <code> Billy Odom </code> to the OU <br> <br> <img width="953" height="386" alt="image" src="https://github.com/user-attachments/assets/b6560dbd-677b-472e-9414-b3414b9cf345" />
 <br>
  At the current point, <code> Billy Odom's </code> hacker still has access to his account <br> <br> <img width="1903" height="826" alt="image" src="https://github.com/user-attachments/assets/f7c52684-df37-47b3-921d-62735bde0aa3" />
 <br>
  7. Opened up <code> Command Prompt </code> as <code> Administrator </code> and ran the code <code> query session /server:192.168.10.100 </code> <br> <br> <img width="560" height="332" alt="image" src="https://github.com/user-attachments/assets/2147ee67-cc0c-4f30-add1-94ed52ddea52" />
 <br>
  8. Ran the code <code> logoff 1 /server:192.168.10.100 </code> <br> <br> <img width="560" height="323" alt="image" src="https://github.com/user-attachments/assets/ce615c78-ade3-4fc8-920e-508b277d1391" />
 <br> <br> <img width="938" height="389" alt="image" src="https://github.com/user-attachments/assets/6b2510ce-98b5-47f0-876f-f5406721b9bc" />  
</details>

### VERIFICATION

*The IT Staff was asked to verify that the security threat has been neutralized. The IT Staff shows that `Billy Odom's` account has been disabled with the password reset several times

<img width="955" height="416" alt="image" src="https://github.com/user-attachments/assets/dd372a18-bfb1-4816-8fef-546a84aabd74" />

*The account has also been forcibly logged off as well*

<img width="560" height="323" alt="image" src="https://github.com/user-attachments/assets/ce615c78-ade3-4fc8-920e-508b277d1391" />

<img width="955" height="400" alt="image" src="https://github.com/user-attachments/assets/4057f02a-15b2-4437-9702-6529164538e2" />

### SCENARIO 9: SECURITY GROUP ACCESS PROVISIONING & TOKEN REFRESH

**SCENARIO:** ***In an enterprise environment, assigning file and folder permissions directly to individual user accounts creates severe administrative overhead and security gaps. To maintain scalable Role-Based Access Control (RBAC), systems administrators provision Global Security Groups in Active Directory and assign permissions to those groups instead. When an employee is added to a new security group, the administrator must also refresh the user's active security token on their client endpoint so the new access rights take effect without delay.***

**USER CASE:** ***Kenneth King, a Sales Representative in the USA Sales division, has been assigned to a cross-regional revenue forecasting project and requires immediate access to the restricted Sales repository (\\ActiveDirectory-DC01\Nexus_Shares\Sales). The Tier 2 System Administrator must connect to Active Directory-DC01, provision a dedicated Global Security Group named Sales_Dept, add Kenneth King to the group, bind the group to the Sales directory permissions, and force a policy and security token refresh on Client01.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-10644                                  PRIORITY: Medium
STATUS: OPEN                                               CATEGORY: Access Control
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Active Directory

====================================================================================

SUBJECT: Provision Global Security Group & Refresh Access Token (Kenneth King)

DESCRIPTION:

Sales management requests immediate read/write folder access for user 'Kenneth King'
(sAMAccountName: kking) to the centralized Sales repository on ActiveDirectory-DC01.
To adhere to Role-Based Access Control (RBAC) standards, permissions must not be
assigned directly to the individual user object. A Tier 2 System Administrator must
create a Global Security Group (Sales_Dept), assign kking as a member, apply
Modify NTFS permissions for the group on the Sales shared directory, and verify
group membership propagation on Client01 via gpupdate /force and whoami /groups.

CONSTRAINTS:

• Permissions must be granted strictly via a Global Security Group, never per-user.
• Group scope must be configured as Global and Group type as Security.
• Active security token propagation must be verified on Client01 via CLI utilities.

====================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>
  1. Logged into <code> DC-01 </code> and went to <code> Active Directory Users and Computers </code> <br> <br> <img width="955" height="391" alt="image" src="https://github.com/user-attachments/assets/542e1057-5d5c-4ffb-9d7d-d45cc8ed6758" />
 <br>
  2. Created a new Group in <code> nexus.local </code> called <code> Sales_Dept_SG </code> <br> <br> <img width="527" height="322" alt="image" src="https://github.com/user-attachments/assets/54075f5e-62a2-4139-a23d-8e90ed4951b2" />
 <br>
  3. Double-clicked <code> Sales_Dept_SG </code>, went to <code> Members </code> and clicked <code> Add </code> <br> <br> <img width="530" height="337" alt="image" src="https://github.com/user-attachments/assets/53ff2f44-454d-4816-af4e-c9f0427ad3d7" />
 <br>
  4. Added <code> Kenneth King (kking) </code> to the new group and clicked <code> Apply </code>  <br> <br> <img width="535" height="329" alt="image" src="https://github.com/user-attachments/assets/17af33bd-4c80-403a-bde9-e7dc1cc4773f" />
 <br>
  5. Verified that there was a folder called <code> Sales </code> under <code> C:\Nexus_Shares </code> <br> <br> <img width="716" height="369" alt="image" src="https://github.com/user-attachments/assets/a33dce54-fbf7-4efa-8cbe-eb4ca2f3daa1" />
 <br>
  6. Right-clicked <code> Sales </code> and went to <code> Properties > Security > Advanced > Disable Inheritance </code> and clicked on <code> Convert inherited permissions into explicit permissions for this object </code> <br> <br> <img width="523" height="324" alt="image" src="https://github.com/user-attachments/assets/8da5c2ca-141b-4937-a9f1-935b364378a1" />
 <br>
  7. Added <code> Sales_Dept_SG </code> to the group, clicked <code> Modify + Allow </code> and clicked <code> Apply </code> <br> <br> <img width="625" height="374" alt="image" src="https://github.com/user-attachments/assets/ac2de840-cf9d-4bbc-b497-076dc55827f2" />
 <br> <br> <img width="524" height="328" alt="image" src="https://github.com/user-attachments/assets/df981e06-c93c-44b1-8511-cff914462d68" />
 <br> 
  8. Logged onto <code> Kenneth King's User Account </code> and ran a <code> Forced Group Policy Update </code> <br> <br> <img width="946" height="409" alt="image" src="https://github.com/user-attachments/assets/02f7d7d1-bf2e-4f57-8e56-4c8214dc0966" />
 <br>
  9. Refreshed the Kerberos Security Token by signing out and signing back into <code> Kenneth King </code>. Ran the command <code> whoami /groups | findstr /i "Sales_Dept" </code> <br> <br> <img width="952" height="308" alt="image" src="https://github.com/user-attachments/assets/7342b2e2-da1f-43c7-9314-24cf35c0d7e6" />
 <br>
  10. Verified that <code> Kenneth King </code> could access <code> Sales </code> via <code> \\ActiveDirectory-DC01\Nexus_Shares\Sales </code> <br> <br> <img width="956" height="410" alt="image" src="https://github.com/user-attachments/assets/78010d6f-2342-4754-aa03-29abff5f537a" />
 <br>
  <code> Sales_Dept_SG </code> now has access to the <code> Sales </code> network folder in <code> DC-01 </code> 
</details>

### VERIFICATION

*`Kenneth King` is instructed to write the command `whoami /groups | findstr /i "Sales_Dept"` and confirm that he is in the `Sales_Dept_SG`*

<img width="956" height="417" alt="image" src="https://github.com/user-attachments/assets/ae24a8c6-5084-429a-8ce8-5a06f51a5ff5" />

*`Kenneth` is then instructed to ensure he has access to the `Sales` folder by typing in File Explorer, `\\ActiveDirectory-DC01\Nexus_Shares\Sales`. He is successfully able to access the folder*

<img width="1546" height="672" alt="image" src="https://github.com/user-attachments/assets/efc57b8a-9096-4111-bba8-5fae773eade0" />

### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-10644                                  PRIORITY: Medium
STATUS: CLOSED                                             CATEGORY: Access Control
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Active Directory

====================================================================================


### SCENARIO 10: STALE COMPUTER OBJECT AUDIT & LIFECYCLE CLEANUP

**SCENARIO:** ***Over time, enterprise Active Directory databases accumulate orphaned computer accounts from retired laptops, replaced desktops, and decommissioned virtual machines. Leaving stale computer objects active introduces unnecessary attack surface area and clutters directory queries. To maintain directory hygiene and security compliance, the systems administrator must periodically audit the domain for inactive workstation records exceeding a 90-day logon threshold, disable and quarantine them for a grace period, and permanently decommission verified stale objects.***

**USER CASE:** ***Infrastructure Operations has requested a routine quarterly directory hygiene audit on Active Directory-DC01 to identify and remove decommissioned endpoint records across the nexus.local domain. The Tier 2 System Administrator must use PowerShell and Active Directory Users and Computers (ADUC) to query computer objects inactive for over 90 days, disable the identified stale workstation account (LEGACY-WS-014), relocate it to a quarantined Staging OU, and execute final object removal.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-10791                                  PRIORITY: Low
STATUS: OPEN                                               CATEGORY: Directory Hygiene
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Active Directory

====================================================================================

SUBJECT: Quarterly Active Directory Stale Computer Object Audit & Cleanup

DESCRIPTION:

Routine infrastructure compliance requires an audit of all domain-joined computer
objects within nexus.local to identify endpoints that have not authenticated
with the Domain Controller in over 90 days.

A Tier 2 System Administrator must query the Active Directory database on
ActiveDirectory-DC01, isolate any inactive workstation objects (flagging target
LEGACY-WS-014), disable the machine account to revoke its domain trust, move it
to a quarantine container (Disabled Computers) for lifecycle tracking, and
complete final deletion once verified decommissioned.

CONSTRAINTS:
• Audit must be executed via Active Directory PowerShell modules on ActiveDirectory-DC01.
• Active production endpoints (ActiveDirectory-DC01 and Client01) must remain untouched.
• Stale object must be disabled and quarantined prior to permanent deletion to follow
standard enterprise change-control safeguards.

====================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>
  1. Logged into <code> DC-01 </code>, opened up <code> PowerShell </code> in <code> Administrator Mode </code>, and created a dummy decommissioned workstation using the command <code> New-ADComputer -Name "LEGACY-WS-014" -SamAccountName "LEGACY-WS-014$" -Description "Decommissioned Finance Desktop - Replaced Q2 2026" -Enabled $true
 </code> <br> <br> <img width="956" height="392" alt="image" src="https://github.com/user-attachments/assets/cd50c910-4fd4-4c31-926f-5d4ac0e4bfbc" />
 <br>
  2. Created a 90-day inactivity cutoff for <code> LEGACY-WS-014 </code> using the code <code> $DaysInactive = 90
$CutoffDate = (Get-Date).AddDays(-$DaysInactive) Get-ADComputer -Filter {LastLogonDate -lt $CutoffDate -or LastLogonDate -notlike "*"} -Properties LastLogonDate, OperatingSystem, Description | Select-Object Name, Enabled, LastLogonDate, Description | Format-Table -AutoSize </code> <br> <br> <img width="958" height="212" alt="image" src="https://github.com/user-attachments/assets/8d3ae43a-f8fc-404c-be2b-ca4053528bce" />
 <br>
  3. Disabled and quarantined <code> LEGACY-WS-014 </code> using the following code <code> Disable-ADAccount -Identity "LEGACY-WS-014$" </code> <br> <br> <img width="951" height="229" alt="image" src="https://github.com/user-attachments/assets/ad0bb32b-868d-4d87-8a9e-1401df89f4e7" />
 <br>
  4. Opened <code> Active Directory Users and Computers </code> and created a new OU called <code> Disabled Computers </code> <br> <br> <img width="530" height="329" alt="image" src="https://github.com/user-attachments/assets/258152a2-3eca-41f0-be41-1a3faeb56349" />
 <br>
  5. Went to <code> Computers </code>, right-clicked on <code> LEGACY-WS-014 </code> and moved it to <code> Disabled Computers </code> <br> <br> <img width="523" height="338" alt="image" src="https://github.com/user-attachments/assets/937445b5-ffc6-4682-9c89-c99cfe05a821" />
 <br>
  6. Purged verified decommissioned workstation using the code <code> Remove-ADComputer -Identity "LEGACY-WS-014$" -Confirm:$false </code> in <code> PowerShell </code> <br> <br> <img width="949" height="251" alt="image" src="https://github.com/user-attachments/assets/4d7ac0e5-02f8-4491-b4fb-20d38612ff50" />
 <br>
  7. Re-ran the audit query using the code <code> $DaysInactive = 90
$CutoffDate = (Get-Date).AddDays(-$DaysInactive) Get-ADComputer -Filter {LastLogonDate -lt $CutoffDate -or LastLogonDate -notlike "*"} -Properties LastLogonDate, OperatingSystem, Description | Select-Object Name, Enabled, LastLogonDate, Description | Format-Table -AutoSize </code> <br> <br> <img width="953" height="303" alt="image" src="https://github.com/user-attachments/assets/3610ac7b-4d01-4f7c-b08e-4a9b865db6d2" />
 <br>
  <code> LEGACY-WS-014 </code> is now purged successfully, decommissioned, and quarantined
</details>

### VERIFICATION

*The IT Staff was asked to verify that `LEGACY-WS-014` was successfully decommissioned and quarantined. The IT Staff ran the query:*

```Get-ADComputer -Identity "LEGACY-WS-014" -Properties Enabled, LastLogonDate, Description | Select-Object Name, Enabled, LastLogonDate, Description```

*Which gave the following result:*

<img width="951" height="310" alt="image" src="https://github.com/user-attachments/assets/c463044e-2b55-489e-8e8d-15669728583e" />

*The IT Staff then showed that `LEGACY-WS-014` was safely put inside the OU `Disabled Computers`

<img width="533" height="326" alt="image" src="https://github.com/user-attachments/assets/12592249-133a-4389-ae1a-fc36b8806490" />

### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-10791                                  PRIORITY: Low
STATUS: CLOSED                                             CATEGORY: Directory Hygiene
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Active Directory

====================================================================================

###  SCENARIO 11: ENTERPRISE FILE SERVER ARCHITECTURE (SMB SHARE & NTFS PERMISSIONS)

**SCENARIO:** ***In a production Windows Server environment, improper file sharing configurations expose sensitive corporate data to lateral movement and unauthorized modification. Relying on default Windows share settings grants broad access to unauthenticated sessions, while leaving NTFS inheritance intact allows standard domain users to read or traverse folders across unrelated departments. To enforce defense-in-depth, the systems administrator must architect a centralized file repository using dual-layer access control: hardening SMB Share permissions at the network boundary while enforcing explicit NTFS Access Control Lists (ACLs) at the filesystem level.***

**USER CASE:** ***USER CASE: Infrastructure Operations requires a hardened, centralized network file share structure on Active Directory-DC01 (\\ActiveDirectory-DC01\Corporate_Data) to host multi-departmental resources securely. The Tier 2 System Administrator must provision the physical directory tree, strip the insecure default 'Everyone' group from SMB Share permissions in favor of 'Authenticated Users' with Change/Read rights, disable NTFS inheritance to prevent unauthorized cross-department browsing, and assign explicit Administrative and Departmental NTFS permissions.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-10918                                  PRIORITY: Medium
STATUS: OPEN                                               CATEGORY: Storage & File Ops
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Windows File Server

====================================================================================

SUBJECT: Provision Hardened Corporate File Share with Dual-Layer SMB & NTFS ACLs

DESCRIPTION:

Corporate Operations requests a standardized, hardened network file share structure
on ActiveDirectory-DC01 (C:\Corporate_Data) to support cross-departmental storage
with strict security boundaries.

A Tier 2 System Administrator must provision the parent directory and departmental
subfolders (Operations, Executive_Reports), remove the default Everyone entry
from the SMB Share permissions list, grant Authenticated Users Change/Read share
access while reserving Full Control for Domain Admins, disable NTFS permission
inheritance on the root container, and configure explicit NTFS ACLs adhering to
the Principle of Least Privilege.

CONSTRAINTS:
• Must remove the default Everyone security principal from SMB Share permissions.
• SMB Share layer must restrict standard employees to Change and Read (no Full Control
at the share level to prevent users from altering permissions over the network).
• NTFS inheritance must be disabled on the root repository to prevent default Users
group read-access leakage.

====================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>
  1. Logged into <code> DC-01 </code> and made a new folder called <code> Corporate_Data </code> 
  2. Added subfolders <code> Operations </code> and <code> Executive_Reports </code> <br> <br> <img width="707" height="387" alt="image" src="https://github.com/user-attachments/assets/840cdc75-da9b-4aae-afb8-ab17049be5c2" />
 <br>
  3. Right-clicked <code> Corporate_Data </code> and went to <code> Properties > Sharing > Advanced Sharing > Share this folder </code> and named it <code> Corporate_Data </code> <br> <br> <img width="429" height="299" alt="image" src="https://github.com/user-attachments/assets/af7809a7-58fa-48fa-99fa-abd61c11e6e6" />
 <br>
  4. Went to <code> Permissions </code>, removed <code> Everyone </code>, and added <code> Authenticated Users </code> and checked <code> Change </code> and <code> Read </code> <br> <br> <img width="519" height="320" alt="image" src="https://github.com/user-attachments/assets/f7cccb35-bd1f-4a65-a17b-b1b848cdee53" />
 <br>
  5. Added <code> Domain Admins </code> and checked <code> Full Control </code> <br> <br> <img width="560" height="323" alt="image" src="https://github.com/user-attachments/assets/9194b981-9c26-4d58-83f7-24bbb67c60c1" />
 <br>
  6. Clicked on <code> Security > Advanced Security > Disable Inheritance > Convert inherited permissions into explicit permissions on this object </code> <br> <br> <img width="542" height="331" alt="image" src="https://github.com/user-attachments/assets/c0a6aa29-db16-437b-90e9-36bbcaea414e" />
 <br>
  7. Verified that <code> SYSTEM </code>, <code> Administrators </code> and <code> Domain Admins </code> all have <code> Full Control </code> <br> <br> <img width="515" height="329" alt="image" src="https://github.com/user-attachments/assets/34591b4b-3ff8-40ff-841c-f0a2603935c2" />
 <br>
  8. Verified that <code> Authenticated Users </code> can only <code> Read and Execute </code>, <code> List contents </code>, and <code> Read </code> with <code> This folder only </code> <br> <br> <img width="623" height="362" alt="image" src="https://github.com/user-attachments/assets/036aa749-b479-47ce-97e6-5709a5e8edae" />
 <br>
  9. Went to <code> Operations </code>, right-clicked and went to <code> Properties > Security > Edit > Add </code> then added <code> Sales_Dept_SG </code> with the <code> Modify </code> permission <br> <br> <img width="722" height="378" alt="image" src="https://github.com/user-attachments/assets/d4f540bd-12d6-43de-aa2a-b755a6c806e2" />
 <br>
  10. Verified that <code> Executive_Reports </code> is only available to <code> Domain Admins </code> <br> <br> <img width="281" height="323" alt="image" src="https://github.com/user-attachments/assets/1f0291ac-0032-4743-a985-263daf6df7b5" />
 <br>
  The dual-laying advanced NFTS security has now been successfully configured
</details>

### VERIFICATION

*`Kenneth King` has been instructed by the `IT Staff` to test and verify the new dual-layer NTFS security configuration. He logs into his account and types in `\\ActiveDirectory-DC01\Corporate_Data` and successfully can access the folder*

<img width="955" height="419" alt="image" src="https://github.com/user-attachments/assets/875bbe0f-2d10-4df0-a1d8-56fd073c6177" />

*When `Kenneth` clicks on `Operations`, he has access to the folder and its contents*

<img width="1550" height="672" alt="image" src="https://github.com/user-attachments/assets/15e3a469-55b6-42ce-bd85-7a9ab4a3cbc7" />

*However, when `Kenneth` tries to access `Executive_Reports`, he is denied access*

<img width="953" height="415" alt="image" src="https://github.com/user-attachments/assets/7cd3792e-087c-402c-a6ee-e298516c0a07" />

### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-10918                                  PRIORITY: Medium
STATUS: CLOSED                                             CATEGORY: Storage & File Ops
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Windows File Server

====================================================================================

### SCENARIO 12: EFFECTIVE PERMISSIONS EVALUATION & INHERITANCE BOUNDARIES

**SCENARIO:** ***When users access shared directories across a Windows network, Windows evaluates two separate permission layers simultaneously: SMB Share permissions (applied at the network entry point) and NTFS permissions (applied at the local filesystem). A common misconfiguration occurs when administrators grant broad Share permissions assuming they override restrictive NTFS permissions—or vice versa—resulting in unexpected access blocks or privilege leaks. To validate access control logic, the systems administrator must evaluate and demonstrate the exact effective permission outcome when conflicting Share and NTFS Access Control Lists (ACLs) intersect.***

**USER CASE:** ***Security Operations has requested a documented verification test on Active Directory-DC01 to confirm that the 'Most Restrictive Wins' rule is properly enforced across network shares. The Tier 2 System Administrator must configure a dedicated test repository (\\ActiveDirectory-DC01\Audit_Verify), assign Full Control at the SMB Share layer while restricting NTFS permissions to Read-only for a standard user account (Kenneth King / kking), verify the computed rights using the Windows Effective Access tool, and validate real-world enforcement from Client01.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-11042                                  PRIORITY: Low
STATUS: OPEN                                               CATEGORY: Security & Compliance
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Windows File Server

====================================================================================

SUBJECT: Evaluate & Verify Combined SMB Share vs. NTFS Effective Permissions

DESCRIPTION:

To validate enterprise file server access control behavior, Security Compliance
requires a documented breakdown and live test of combined SMB Share and NTFS
permissions.

Specifically, the Tier 2 System Administrator must evaluate the security outcome
when a standard domain user (kking) is granted Full Control at the SMB Share
level but restricted to Read at the NTFS folder level, verify the result using
the Effective Access tab on ActiveDirectory-DC01, and confirm enforcement by
attempting to read and write data over the network from Client01.

CONSTRAINTS:
• Test directory must isolate NTFS inheritance so default Users group permissions
do not skew the evaluation.
• Evaluation must be verified both via the Windows Effective Access analyzer on
ActiveDirectory-DC01 and via live UNC access from Client01.

====================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>
  1. Logged into <code> DC-01 </code> and created the folder <code> Audit_Verify </code> <br> <br> <img width="698" height="376" alt="image" src="https://github.com/user-attachments/assets/859e26f9-fcfc-48ba-a1b9-82c6131170c5" />
 <br>
  2. Right-clicked on <code> Audit_Verify </code> and went to <code> Properties > Sharing > Advanced Sharing > Share this folder </code> and verified it was named <code>Audit_Verify </code> <br> <br> <img width="697" height="365" alt="image" src="https://github.com/user-attachments/assets/446218cc-95c4-4223-8ee5-424ed9d576d8" />
 <br>
  3. Clicked <code> Permissions </code> and added <code> Kenneth King </code> with <code> Full Control </code> <br> <br> <img width="301" height="310" alt="image" src="https://github.com/user-attachments/assets/0ad69d0b-d77a-4281-bf4c-23fca4970a46" />
 <br>
  4. Went to <code> Security > Advanced > Disable inheritance > Convert inherit permissions into explicit permissions on this object </code> <br> <br> <img width="517" height="321" alt="image" src="https://github.com/user-attachments/assets/82ef3f23-0f88-4236-bd6d-85e8645f4a74" />
 <br>
  5. Removed <code> Users </code> from <code> Security </code> and added <code> Kenneth King </code> with <code> Read & execute </code>, <code> List folder contents </code>, and <code> Read </code> permissions <br> <br> <img width="626" height="371" alt="image" src="https://github.com/user-attachments/assets/d6d9f379-7dd9-4ce1-98dd-cf80eab88a1f" />
 <br>
  6. Created a <code> txt file </code> called <code> Compliace_Notice.txt </code> with the text <code> "Read only verification text." </code>, then saved it in <code> Audit_Verification </code> <br> <br> <img width="762" height="376" alt="image" src="https://github.com/user-attachments/assets/31e612ec-54d5-4b48-af9c-0fd6ea15cc81" />
 <br>
  7. Right-clicked <code> Audit_Verify </code> and went to <code> Properties > Security > Advanced > Effective Access </code> and added <code> Kenneth King </code> <br> <br> <img width="515" height="334" alt="image" src="https://github.com/user-attachments/assets/5a932bfa-7b80-47f6-8a1b-c133d8091764" />
 <br>
  8. Went to <code> View Effective Access </code> for <code> Kenneth King </code> and made sure that only <code> Traverse folder/execute file </code>, <code> List folder/read data </code>, <code> Read attributes </code>, and <code> Read extended attributes </code> are all checkmarked while everything else has a cross mark <br> <br> <img width="533" height="337" alt="image" src="https://github.com/user-attachments/assets/16a4fa25-f2bc-42f9-9a00-d4daceec4e2b" />
 <br>
  9. Logged into <code> CLIENT-01 </code> as <code> Kenneth King </code>, typed in <code> \\ActiveDirectory-DC01\Audit_Verify </code> and verified that <code> Compliace_Notice.txt </code> can be read and accessed <br> <br> <img width="954" height="413" alt="image" src="https://github.com/user-attachments/assets/45c0aaa1-f9b0-4b3d-af28-10d80b5d25e4" />
 <br>
  10. Verified that nothing can be created inside <code> Audit_Verify </code> <br> <br> <img width="577" height="284" alt="image" src="https://github.com/user-attachments/assets/1924316c-913b-491f-8b1c-d1decc79b79a" />
 <br>
</details>

### VERIFICATION

*`Kenneth King` is instructed by the `IT Staff` to verify if the new `Effective Permissions and Inheritance` has been set up properly. `Kenneth` logs into his account, types in `\\ActiveDirectory-DC01\Audit_Verify` in `File Explorer`, and is able to read `Compliance_Notice.txt` which says `Read-only verification test.`

<img width="955" height="413" alt="image" src="https://github.com/user-attachments/assets/92344cb9-1bb6-4522-80b5-a741f8e206f2" />

*However, `Kenneth` is unable to create any files inside of the `Audit_Verify` folder*

<img width="952" height="421" alt="image" src="https://github.com/user-attachments/assets/1e858424-b10a-481c-a160-c5ba58ee4f8b" />

### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-11042                                  PRIORITY: Low
STATUS: CLOSED                                             CATEGORY: Security & Compliance
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Windows File Server

====================================================================================

### SCENARIO 13: ISOLATED DEPARTMENTAL VAULT & ACCESS-BASED ENUMERATION (SECURE HR)

**SCNENARIO:** ***Human Resources departments store highly confidential employee records, compensation ledgers, and compliance documentation that must remain strictly inaccessible to general corporate personnel. Leaving default NTFS inheritance intact or relying solely on basic share permissions exposes sensitive directories to unauthorized browsing and directory enumeration. To guarantee total data confidentiality, the systems administrator must provision a dedicated security group, build an isolated directory with disabled NTFS inheritance, strip all non-HR principals, and enable Access-Based Enumeration (ABE) so unauthorized users cannot view or open the folder over the network.***

**USER CASE** ***Human Resources Management requires a locked-down network storage repository on Active Directory-DC01 (\\ActiveDirectory-DC01\Nexus_Shares\HRGroup) exclusively for verified HR staff (such as HR Specialist Deborah Nelson). All other standard corporate employees across Finance, Sales, and Operations (including Aaron English and Kenneth King) must be completely blocked from opening or viewing the HRGroup directory when browsing the corporate network shares from Client01.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-11185                                  PRIORITY: High
STATUS: OPEN                                               CATEGORY: Data Security
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Windows File Server

====================================================================================
SUBJECT: Provision Isolated Secure HR Repository (HRGroup) with Strict Access Controls

DESCRIPTION:

Human Resources requires an isolated network directory named HRGroup inside the
centralized C:\Nexus_Shares storage structure on ActiveDirectory-DC01.
Due to strict confidentiality compliance, only verified Human Resources personnel
may view, open, or modify files inside HRGroup. A Tier 2 System Administrator must
create a dedicated Global Security Group (HR_Dept), assign verified HR staff to the
group, disable NTFS inheritance on HRGroup, remove all broad Users and
Authenticated Users read entries, grant Modify permissions exclusively to HR_Dept
(alongside SYSTEM and Domain Admins), and verify that unauthorized standard
employees receive Access Denied or cannot enumerate the directory from Client01.

CONSTRAINTS:

• Directory must be named HRGroup inside C:\Nexus_Shares on ActiveDirectory-DC01.
• NTFS inheritance must be completely disabled to eliminate inherited read permissions.
• Access must be restricted strictly via the HR_Dept Global Security Group.
• Non-HR employees must be completely blocked from opening or viewing folder contents.

====================================================================================

<details>
  <summary> <h4> RESOLUTION </h4>  </summary>

  1. Logged into <code> DC-01 </code>, went to <code> Active Directory Users and Computers </code>, and made a new Group called <code> HR_Dept_SG </code> <br> <br> <img width="956" height="392" alt="image" src="https://github.com/user-attachments/assets/8a85a89a-53e5-405a-823c-6685a145a0b1" />
 <br>
  2. Added the <code> US HR Department </code> to the Group <br> <br> <img width="268" height="302" alt="image" src="https://github.com/user-attachments/assets/2adb6bdd-4eb1-48cd-9dcf-5d61cfa0a3c3" />
  3. Went to the <code> C: </code> in <code> File Explorer </code> and made a new folder called <code> HRGroup </code> <br> <br> <img width="713" height="391" alt="image" src="https://github.com/user-attachments/assets/7ee0b700-589b-4e1c-a14b-8ca0c9ea54d6" />
 <br>
  4. Created a file called <code> HR-CONFIDENTIAL </code> and put it inside <code> HRGroup </code> <br> <br> <img width="749" height="376" alt="image" src="https://github.com/user-attachments/assets/e54b54bf-35cf-4391-be93-940cb62e5e04" />
 <br>
  5. Right-clicked <code> HRGroup </code> and went to <code> Properties > Security > Advanced > Disable inheritance > Convert inherited permissions into explicit permissions on this object </code> <br> <br> <img width="704" height="366" alt="image" src="https://github.com/user-attachments/assets/b26efb65-e149-4c35-8a92-756e6c9ad523" />
 <br>
 6. Removed <code> Users </code>, <code> Authenticated Users </code>, and <code> CREATOR OWNER </code> while adding <code> Domain Admins </code> with <code> Full Control </code> <br> <br> <img width="525" height="336" alt="image" src="https://github.com/user-attachments/assets/94e1e84c-203c-4589-b992-c8d77020fec6" />
 <br>
 7. Added <code> HR_Dept_SG </code> as a Principal with <code> Read & execute </code>, <code> List folder contents </code>, and <code> Read </code>, and <code> Write </code> on <code> This folder, subfolder, and files </code> <br> <br> <img width="617" height="383" alt="image" src="https://github.com/user-attachments/assets/cb35a1bf-cdb2-4f9a-a799-5343e31351ce" />
 <br>
 8. Went to <code> Server Manager > File and Storage Services > Shares </code> <br> <br> <img width="956" height="413" alt="image" src="https://github.com/user-attachments/assets/3ef7675b-529a-4367-9a6a-421423267d0d" />
 <br>
 9. Right-clicked <code> Nexus_Shares </code> and went to <code> Properties > Settings </code>, then checked <code> Enable access-based enumeration </code> and clicked <code> Apply </code> <br> <br> <img width="958" height="413" alt="image" src="https://github.com/user-attachments/assets/2d7d9e46-adfd-4698-89e8-9b2908c67ffc" />
 <br>

 The folder now has access-based enumeration configured.
</details>

### VERIFICATION

*`Aaron English` is instructed by the `IT Staff` to log into his account to verify the new `Access-Based Enumeration` settings. `Aaron` logs in and types in `\\ActiveDirectory-DC01\Nexus_Shares` in `File Explorer`. He only sees `Sales` and does not see the `HRGroup` folder

<img width="958" height="409" alt="image" src="https://github.com/user-attachments/assets/5d6c8da3-129c-4e9e-9e3f-12eb4b50bcdb" />

*When `Aaron` tries to type in `\\ActiveDirectory-DC01\Nexus_Shares\HRGroup`, the error `Windows cannot access \\ActiveDirectory-DC01\Nexus_Shares\HRGroup` showing the new security and account-based enumeration is working as intended*

<img width="952" height="418" alt="image" src="https://github.com/user-attachments/assets/e0bc8e4c-0f10-4797-93ee-8bd728389a9d" />

*Later, `Mary Garcia` is instructed by the `IT Staff` is log into her account to try and access the new HR folder. She logs in, types in `\\ActiveDirectory-DC01\Nexus_Shares` and is able to successfully see `HRGroup`*

<img width="957" height="411" alt="image" src="https://github.com/user-attachments/assets/3ed19938-ab0f-4141-b7ea-11b294663c92" />

*`Mary` can also view the file `HR_CONFIDENTIAL`*

<img width="956" height="412" alt="image" src="https://github.com/user-attachments/assets/f62fd001-55f1-4229-8b84-28309c4bc07a" />

*As well as type `\\ActiveDirectory-DC01\Nexus_Shares\HRGroup` to view the folder*

<img width="575" height="281" alt="image" src="https://github.com/user-attachments/assets/21725d10-0b6d-4b06-8018-97cf865a8633" />

<img width="571" height="299" alt="image" src="https://github.com/user-attachments/assets/194209fb-f023-4fb1-aefb-3e3d79eab356" />

### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-11185                                  PRIORITY: High
STATUS: CLOSED                                             CATEGORY: Data Security
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Windows File Server

====================================================================================

### SCENARIO 14: THIRD-PARTY VENDOR WRITE-ONLY DROP BOX 

**SCENARIO:** ***Organizations frequently collaborate with external contractors and third-party vendors who must deliver project reports or audit files onto an internal file server. Granting standard Modify or Read/Write permissions exposes existing sensitive submissions from other vendors or internal teams to unauthorized viewing, copying, or tampering. To enforce strict zero-trust boundaries, the systems administrator must provision an isolated contractor identity and configure granular Special NTFS Permissions (Write-Only / Drop Box) that allow file uploads while completely blocking directory listing, file reading, and server browsing.***

**USER CASE:** ***External compliance auditor Marcus Vance (contractor account: mvance) requires a temporary, secure drop box directory on Active Directory-DC01 (\\ActiveDirectory-DC01\VendorFiles) to upload quarterly security audit deliverables. The Tier 2 System Administrator must create a dedicated contractor account and security group, provision the VendorFiles share, strip all default inheritance and broad domain read rights, and configure Special NTFS Write-Only permissions so Marcus Vance can deposit files from Client01 without being able to list, open, or browse any files inside VendorFiles or anywhere else on the server.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-11309                                  PRIORITY: Medium
STATUS: OPEN                                               CATEGORY: External Access & Security
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Windows File Server

====================================================================================

SUBJECT: Provision Write-Only Vendor Drop Box (VendorFiles) with Special NTFS ACLs

DESCRIPTION:

Operations has onboarded an external third-party contractor ('Marcus Vance',
sAMAccountName: mvance) who requires a temporary upload location on
ActiveDirectory-DC01 (C:\Nexus_Shares\VendorFiles) to submit project reports.
To prevent cross-contamination or unauthorized browsing of existing server data,
the repository must function strictly as a write-only drop box. A Tier 2 System
Administrator must provision a restricted contractor account (mvance) and security
group (External_Vendors), share VendorFiles directly over SMB so the contractor
does not traverse parent shares, disable NTFS inheritance, and assign granular
Special NTFS permissions (Create files / write data on This folder only) while
denying/omitting List folder / read data permissions.

CONSTRAINTS:

• External contractor must be provisioned as a dedicated, isolated domain account
(mvance) with zero membership in departmental security groups.
• Directory must be shared directly as \\ActiveDirectory-DC01\VendorFiles to
isolate the entry point from parent directories.
• Contractor must be able to upload/paste files into VendorFiles from Client01,
but must receive Access Denied when attempting to list contents or read files.

====================================================================================

 <details>
  <summary> <h4> RESOLUTION </h4>  </summary>
   1. Logged into <code> DC-01 </code>, went to <code> Active Directory Users and Computers </code>, made an OU called <code> External Contractors </code>, and made a new group called <code> External_Contractors_SG </code> 
   2. Made a new user named <code> Mike Vance </code> and moved him into <code> External_Contractors_SG </code> <br> <br> <img width="613" height="347" alt="image" src="https://github.com/user-attachments/assets/f4e3c1d6-528d-4f29-ae65-39938aefb11a" />
 <br>
   3. Made a new folder under the <code> C: </code> called <code> Vendor Files </code> and added a file called <code> Confidential_Vendor_Audit.txt </code> <img width="773" height="352" alt="image" src="https://github.com/user-attachments/assets/c43068f2-864b-4a69-ad89-b5aafddfb0bd" />

   4. Right-clicked <code> Vendor Files </code> and went to <code> Properties > Sharing > Advanced Sharing > Share this folder </code> and changed the Share name to <code> VendorFiles </code> <br>
   5. Clicked <code> Permissions </code>, removed <code> Everyone </code>, added <code> External_Vendors_SG </code> with <code> Change </code> and <code> Read </code> permissions, and added <code> Domain Admins </code> with <code> Full Control </code> <br>
   6. Went to <code> Security > Advanced > Disable inheritance > Convert inherited permissions into explicit permissions on this object </code> <br>
   7. Removed <code> Users </code>, <code> Authenticated Users </code>, and <code> CREATOR OWNER </code> while leaving <code> SYSTEM </code> and <code> Administrators </code> / <code> Domain Admins </code> <br>
   8. Clicked <code> Add > Select a principal </code>, added <code> External_Contractors_SG </code>, set <code> Applies to: This folder only </code>, clicked <code> Show advanced permissions </code>, and checked only <code> Create files / write data </code> and <code> Create folders / append data </code> <br> <br> <img width="713" height="383" alt="image" src="https://github.com/user-attachments/assets/5c4045fc-aaaa-4ea5-9729-e16d97f00aa1" />
 <br>
</details>

### VERIFICATION

*`Mike Vance` is instructed by the `IT Staff` to log into his account on `Client01` to test the new `VendorFiles` drop box. `Mike` creates a test file called `Audit_Upload.txt` on his Desktop and successfully copies it to `\\ActiveDirectory-DC01\VendorFiles\`*

<img width="959" height="381" alt="image" src="https://github.com/user-attachments/assets/d3feb6df-4fed-4283-a254-11f15f15eea2" />


*However, when `Mike` attempts to open `\\ActiveDirectory-DC01\VendorFiles` in `File Explorer` or list its contents, Windows blocks him with `Access Denied`, confirming he cannot view `Confidential_Vendor_Audit.txt` or browse the server*

<img width="959" height="392" alt="image" src="https://github.com/user-attachments/assets/3f6e9edd-81d8-47a9-bf63-de2c923bacd2" />


### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-11309                                  PRIORITY: Medium
STATUS: CLOSED                                             CATEGORY: External Access & Security
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Windows File Server

====================================================================================


### SCENARIO 15: ACCESS-BASED ENUMERATION (DYNAMIC FOLDER VISIBILITY)

**SCENARIO:** ***By default, when a user connects to a shared parent folder on a Windows file server, Windows displays every subfolder inside it—even folders the user does not have permission to open. Showing restricted folders (like Finance, HR, or Executive directories) invites clutter and unnecessary Help Desk tickets when users click them and get "Access Denied." To hide restricted folders automatically, the systems administrator enables Access-Based Enumeration (ABE) on the SMB share so users only see the specific folders they have NTFS read permissions to access.***

**USER CASE:** ***Standard employees across different departments connect to the centralized shared directory on ActiveDirectory-DC01 (`\\ActiveDirectory-DC01\Nexus_Shares`). Currently, a Sales representative like Kenneth King can see restricted departmental folders such as `HRGroup` even though he cannot open them. The Tier 2 System Administrator must enable Access-Based Enumeration on the `Nexus_Shares` SMB share via Server Manager on `ActiveDirectory-DC01` and verify from `Client01` that `Kenneth King` only sees the folders he is authorized to access.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-11420                                  PRIORITY: Low
STATUS: OPEN                                               CATEGORY: File Server & Access
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Windows File Server

====================================================================================

SUBJECT: Enable Access-Based Enumeration (ABE) on Nexus_Shares

DESCRIPTION:
Departmental managers report that employees browsing `\\ActiveDirectory-DC01\Nexus_Shares` 
can view the folder names of restricted directories belonging to other departments 
(such as `HRGroup`), resulting in confusion and repeated Access Denied prompts.

A Tier 2 System Administrator must connect to `ActiveDirectory-DC01`, open Server 
Manager File and Storage Services, enable Access-Based Enumeration on the `Nexus_Shares` 
SMB share, and verify from `Client01` that unauthorized folders are dynamically hidden 
for standard users (such as `Kenneth King` / `kking`) while authorized folders remain 
visible.

CONSTRAINTS:
- Access-Based Enumeration must be configured on the `Nexus_Shares` SMB share on `DC01`.
- Existing NTFS permissions on `Sales` and `HRGroup` must remain intact.
- Verification must confirm `HRGroup` is hidden from `kking` on `Client01` while `Sales` remains visible.

====================================================================================

 <details>
  <summary> <h4> RESOLUTION </h4>  </summary>
   1. Logged into <code> ActiveDirectory-DC01 </code> and opened <code> Server Manager > File and Storage Services > Shares </code> <br>
   2. Right-clicked <code> Nexus_Shares </code> and selected <code> Properties > Settings </code> <br>
   3. Checked <code> Enable access-based enumeration </code> and clicked <code> Apply </code> and <code> OK </code> <br> <br> <img width="948" height="413" alt="image" src="https://github.com/user-attachments/assets/6f754467-f3b6-4240-8035-9ffadc22cf1b" />
 <br>
</details>

### VERIFICATION

*`Kenneth King` (`kking`) is instructed by the `IT Staff` to log into `Client01` and browse to `\\ActiveDirectory-DC01\Nexus_Shares` in `File Explorer`. With Access-Based Enumeration enabled, `Kenneth` can see and open the `Sales` folder, while restricted folders like `HRGroup` are completely hidden from his view*

<img width="958" height="416" alt="image" src="https://github.com/user-attachments/assets/d99b81e1-f629-40a3-85a9-b17108e4606a" />

### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-11420                                  PRIORITY: Low
STATUS: CLOSED                                             CATEGORY: File Server & Access
ASSIGNED TO: Tier 2 System Admin                           SYSTEM: Windows File Server

====================================================================================

### ADVANCED CAPSTONE SCENARIOS

These concluding scenarios act as capstone tasks, focusing on deeper system administration concepts such as permission delegation, password policies, and directory recovery.

### SCENARIO 16: ACTIVE DIRECTORY DATABASE INTEGRITY CHECKS (NTDSUTIL)

### SCENARIO 16: ACTIVE DIRECTORY DATABASE INTEGRITY CHECKS (NTDSUTIL)

**SCENARIO:** ***Active Directory stores all domain user accounts, groups, computer objects, and policies inside a single database file named `ntds.dit`. Over time, unexpected power loss, storage glitches, or heavy directory changes can cause low-level database corruption. Because the Active Directory Domain Services (NTDS) service locks `ntds.dit` while the Domain Controller is running normally, an administrator must temporarily stop the NTDS service and use the built-in `ntdsutil` command-line tool to inspect the physical file integrity and run a semantic database analysis without damaging live records.***

**USER CASE:** ***Following routine virtual infrastructure maintenance on `ActiveDirectory-DC01`, the administrator must perform a proactive health check on the `nexus.local` directory database (`C:\Windows\NTDS\ntds.dit`). Using an elevated Command Prompt on `ActiveDirectory-DC01`, the administrator must temporarily stop the Active Directory Domain Services service, run `ntdsutil` file integrity and semantic database checks to confirm zero corruption, and restart the NTDS service cleanly.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-11510                                  PRIORITY: Low
STATUS: OPEN                                               CATEGORY: Directory Maintenance
ASSIGNED TO: System Administrator                          SYSTEM: Active Directory

====================================================================================

SUBJECT: Perform Active Directory Database Integrity & Semantic Analysis (ntdsutil)

DESCRIPTION:
Routine maintenance requires verifying the health and structural integrity of the 
Active Directory database (`ntds.dit`) on `ActiveDirectory-DC01`.

A System Administrator must open an elevated terminal on `ActiveDirectory-DC01`, 
temporarily stop the `NTDS` service so the database is unlocked for offline inspection, 
execute `ntdsutil` file integrity and semantic database analysis checks (`go`), 
confirm zero errors are reported, and restart the `NTDS` service to restore domain 
authentication.

CONSTRAINTS:
- Must be executed locally on `ActiveDirectory-DC01` from an elevated Command Prompt.
- The `NTDS` service must be restarted immediately after the checks complete so 
  `Client01` authentication is not interrupted.
- Do not run destructive repair commands unless actual corruption is detected.

====================================================================================

 <details>
  <summary> <h4> RESOLUTION </h4>  </summary>
   1. Logged into <code> ActiveDirectory-DC01 </code> and opened <code> Command Prompt </code> as Administrator <br>
   2. Ran <code> net stop ntds </code> and confirmed with <code> Y </code> to temporarily stop Active Directory Domain Services and unlock <code> ntds.dit </code> <br>
   3. Launched <code> ntdsutil </code>, ran <code> activate instance ntds </code>, entered <code> files </code>, and executed <code> integrity </code> to verify physical database health <br>
   4. Returned to the main prompt, entered <code> semantic database analysis </code>, enabled <code> verbose on </code>, and ran <code> go </code> to verify logical object consistency <br>
   5. Exited <code> ntdsutil </code> and ran <code> net start ntds </code> to bring Active Directory Domain Services back online <br>
</details>

<details>
  <summary> <h3> SCREENSHOTS </h3>   </summary>
<img width="941" height="389" alt="image" src="https://github.com/user-attachments/assets/38c985c5-7b1e-42e9-953c-b21102a5cc69" /> <br> <br>

<img width="956" height="234" alt="image" src="https://github.com/user-attachments/assets/d28e96b8-757e-4b34-b6ef-516d7c7c8e12" /> <br> <br>

<img width="956" height="236" alt="image" src="https://github.com/user-attachments/assets/8ae23575-44ca-4638-aeb7-acd2984fdaeb" /> <br> <br>

<img width="956" height="392" alt="image" src="https://github.com/user-attachments/assets/874311bd-2e5a-4288-b614-2e243a90daed" /> <br> <br>

<img width="944" height="388" alt="image" src="https://github.com/user-attachments/assets/09ee6f95-39e2-4c72-91c0-9b5aca560c0e" />

</details>

### VERIFICATION

*The `System Administrator` reviews the `ntdsutil` terminal output on `ActiveDirectory-DC01`, confirming that the physical `integrity` check returned `Integrity check successful` and the `semantic database analysis` completed with `0 errors` before restarting the `NTDS` service*

<img width="956" height="392" alt="image" src="https://github.com/user-attachments/assets/874311bd-2e5a-4288-b614-2e243a90daed" />

<img width="944" height="388" alt="image" src="https://github.com/user-attachments/assets/09ee6f95-39e2-4c72-91c0-9b5aca560c0e" />


### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-11510                                  PRIORITY: Low
STATUS: CLOSED                                             CATEGORY: Directory Maintenance
ASSIGNED TO: System Administrator                          SYSTEM: Active Directory

====================================================================================

### SCENARIO 17: ORGANIZATIONAL UNIT (OU) PERMISSION DELEGATION

### SCENARIO 17: ORGANIZATIONAL UNIT (OU) PERMISSION DELEGATION

**SCENARIO:** ***In an Active Directory environment, giving Tier 1 Help Desk technicians full Domain Admin rights just so they can reset user passwords is a major security risk (violating the Principle of Least Privilege). Instead, administrators use the Delegation of Control Wizard to grant specific, limited administrative permissions—such as resetting passwords and unlocking accounts—strictly on a single Organizational Unit (OU), keeping the rest of the domain completely protected.***

**USER CASE:** ***A newly onboarded Tier 1 Help Desk technician, Brandon Reed (`breed`), needs to reset passwords and unlock accounts for users inside the `Standard Employees` OU without having Domain Admin privileges or access to executive/service accounts. The System Administrator must create a `Tier1_HelpDesk` security group on `ActiveDirectory-DC01`, delegate password-reset and account-unlock permissions strictly on the `Standard Employees` OU, and verify from `Client01` that Brandon Reed can reset a standard user's password while remaining blocked from modifying accounts in other OUs.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-11604                                  PRIORITY: Medium
STATUS: OPEN                                               CATEGORY: Access Control & Delegation
ASSIGNED TO: System Administrator                          SYSTEM: Active Directory

====================================================================================

SUBJECT: Delegate Password Reset & Account Unlock Rights on Standard Employees OU

DESCRIPTION:
To enforce the Principle of Least Privilege, Tier 1 Help Desk staff must be able to 
perform routine password resets and account unlocks for standard employees without 
being added to the `Domain Admins` security group.

A System Administrator must provision a `Tier1_HelpDesk` Global Security Group on 
`ActiveDirectory-DC01`, add Help Desk technician `Brandon Reed` (`breed`) to the group, 
run the Delegation of Control Wizard on the `Standard Employees` OU to grant password 
reset and `lockoutTime` write permissions, and verify on `Client01` that `breed` can 
reset a user password inside `Standard Employees` while receiving Access Denied on 
accounts outside that OU.

CONSTRAINTS:
- Permissions must be delegated via a Global Security Group (`Tier1_HelpDesk`), not directly to a user account.
- Delegated rights must apply exclusively to the `Standard Employees` OU.
- Technician account (`breed`) must remain a standard domain user outside the delegated OU.

====================================================================================

### RESOLUTION

1. Logged into <code> ActiveDirectory-DC01 </code> and opened <code> Active Directory Users and Computers </code>
2. Created a new Global Security Group named <code> Tier1_HelpDesk </code> and a standard user account for technician <code> Brandon Reed </code> (<code> breed </code>), then added <code> breed </code> to <code> Tier1_HelpDesk </code>
3. Right-clicked the <code> Standard Employees </code> Organizational Unit and selected <code> Delegate Control... </code>
4. Added <code> Tier1_HelpDesk </code> in the Delegation of Control Wizard and selected <code> Reset user passwords and force password change at next logon </code>
5. Ran a secondary custom delegation task on <code> Standard Employees </code> granting <code> Read lockoutTime </code> and <code> Write lockoutTime </code> on <code> User objects </code> so the group can unlock locked-out accounts

 <details>
  <summary> <h3> SCREENSHOTS </h3>  </summary>
  <img width="539" height="352" alt="image" src="https://github.com/user-attachments/assets/efcdc72c-6558-4df5-9c80-68cf7640b971" /> <br> <br>
</details>

### VERIFICATION

*`Brandon Reed` (`breed`) launches `Active Directory Users and Computers` under his standard technician credentials and successfully resets a user password inside the `Standard Employees` OU. When attempting to modify or reset passwords for accounts located outside `Standard Employees`, Windows blocks the request with `Access Denied`*

<img width="950" height="412" alt="image" src="https://github.com/user-attachments/assets/280d5e1f-478a-4cef-ac2b-5acfa7c597f4" />

<img width="1553" height="672" alt="image" src="https://github.com/user-attachments/assets/c0e6d2b8-20e0-4579-8608-78c4b9389e05" />


### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-11604                                  PRIORITY: Medium
STATUS: CLOSED                                             CATEGORY: Access Control & Delegation
ASSIGNED TO: System Administrator                          SYSTEM: Active Directory

====================================================================================

### SCENARIO 18: USER RIGHTS ASSIGNMENT MODIFICATION (GPO SECURITY HARDENING)

**SCENARIO:** ***In a Windows domain, User Rights Assignments control sensitive system-level actions on servers and workstations—such as who is allowed to sign in locally, shut down a system, or connect over Remote Desktop Services (RDP). Leaving default logon rights overly broad exposes endpoints and servers to unauthorized interactive sessions or lateral movement. To enforce strict access boundaries, the systems administrator uses Group Policy (GPO) to explicitly define which security groups are permitted to log on locally or remotely, blocking all unauthorized standard users.***

**USER CASE:** ***Security Compliance requires locking down interactive logon privileges on corporate workstations (`Client01`) so only authorized IT personnel and standard employees can sign in locally, while explicitly blocking external contractors (`External_Contractors_SG`) from logging into domain workstations. The System Administrator must create a Group Policy Object (`GPO_Restrict_Workstation_Logon`) on `ActiveDirectory-DC01`, configure the User Rights Assignment policy (`Deny log on locally`) to block `External_Contractors_SG`, link it to the workstation OU, and verify on `Client01` that contractor `Mike Vance` (`mvance`) is blocked from signing in.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-11715                                  PRIORITY: Medium
STATUS: OPEN                                               CATEGORY: Security Hardening
ASSIGNED TO: System Administrator                          SYSTEM: Group Policy (GPO)

====================================================================================

SUBJECT: Enforce Workstation Logon Restrictions via User Rights Assignment GPO

DESCRIPTION:
Security Operations requires restricting interactive workstation access on `Client01` 
to ensure external third-party contractors (`External_Contractors_SG`) cannot sign 
into internal domain-joined workstations locally.

A System Administrator must create a dedicated Group Policy Object 
(`GPO_Restrict_Workstation_Logon`) in Group Policy Management (`gpmc.msc`) on 
`ActiveDirectory-DC01`, modify the `Deny log on locally` User Rights Assignment 
setting to include `External_Contractors_SG`, link the GPO to the `Computers` / 
`Workstations` container, force a policy refresh on `Client01`, and verify that 
contractor `Mike Vance` (`mvance`) receives a logon restriction error when attempting 
to sign in.

CONSTRAINTS:
- Policy must be enforced centrally via Group Policy (`gpmc.msc`), not local `secpol.msc`.
- Must target the `External_Contractors_SG` Global Security Group.
- Standard domain employees must retain normal interactive logon access on `Client01`.

====================================================================================

### RESOLUTION

1. Logged into <code> ActiveDirectory-DC01 </code> and opened <code> Group Policy Management </code> (<code> gpmc.msc </code>)
2. Created a new Group Policy Object named <code> GPO_Restrict_Workstation_Logon </code> and opened it in the Group Policy Management Editor
3. Navigated to <code> Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment </code>
4. Opened <code> Deny log on locally </code>, enabled the policy setting, and added the <code> External_Contractors_SG </code> security group
5. Linked <code> GPO_Restrict_Workstation_Logon </code> to the active domain/workstation OU and ran <code> gpupdate /force </code> on <code> Client01 </code>

 <details>
  <summary> <h3> SCREENSHOTS </h3>  </summary>
   <img width="956" height="386" alt="image" src="https://github.com/user-attachments/assets/5dbdd87b-a514-4adc-85dc-29de0109ea4a" /> <br> <br>
</details>

### VERIFICATION

*On `Client01`, an interactive sign-in attempt using external contractor credentials (`Mike Vance` / `mvance`) is immediately blocked at the Windows logon screen with the message: `The sign-in method you're trying to use isn't allowed. For more info, contact your network administrator.`*

<img width="930" height="392" alt="image" src="https://github.com/user-attachments/assets/8dbd8bef-ef35-4131-9c38-f1f571e52581" />
<img width="1597" height="672" alt="image" src="https://github.com/user-attachments/assets/95d9b11a-dee9-49d0-be24-85bed9669441" />


### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-11715                                  PRIORITY: Medium
STATUS: CLOSED                                             CATEGORY: Security Hardening
ASSIGNED TO: System Administrator                          SYSTEM: Group Policy (GPO)

====================================================================================

### SCENARIO 19: FINE-GRAINED PASSWORD POLICIES (FGPP)

**SCENARIO:** ***By default, Active Directory enforces a single domain-wide password policy through the Default Domain Policy GPO. However, privileged accounts—such as IT Administrators and Domain Admins—carry far higher risk than standard employees and require stricter authentication standards (longer minimum password length, shorter maximum password age, and tighter account lockout thresholds). Instead of forcing 16-character passwords on regular staff, administrators use Password Settings Objects (PSOs) in the Active Directory Administrative Center (ADAC) to apply strict password rules exclusively to privileged security groups.***

**USER CASE:** ***Security Governance requires enforcing a stricter password policy for all IT staff (`IT_Admins_SG`) without impacting standard domain users. The System Administrator must open the Active Directory Administrative Center (`dsac.exe`) on `ActiveDirectory-DC01`, create a Password Settings Object named `PSO_IT_Admins_Strict` requiring a 16-character minimum length and a 3-attempt lockout threshold, link it directly to `IT_Admins_SG`, and verify via PowerShell (`Get-ADUserResultantPasswordPolicy`) that an IT administrator account inherits the 16-character policy while a standard employee remains on the baseline domain policy.***

**SUPPORT TICKET**

====================================================================================

TICKET ID: INC-2026-11822                                  PRIORITY: High
STATUS: OPEN                                               CATEGORY: Identity & Access Governance
ASSIGNED TO: System Administrator                          SYSTEM: Active Directory Administrative Center (ADAC)

====================================================================================

SUBJECT: Enforce 16-Character Fine-Grained Password Policy for IT Administrators

DESCRIPTION:
To mitigate brute-force and credential-stuffing risks against privileged accounts, 
Information Security requires a Fine-Grained Password Policy applied exclusively 
to members of `Tier1_HelpDesk`.

A System Administrator must create a Password Settings Object (`PSO_IT_Admins_Strict`) 
in the Active Directory Administrative Center (`dsac.exe`) on `ActiveDirectory-DC01` 
with a 16-character minimum password length, 60-day maximum password age, 24-password 
history, and a 3-attempt lockout threshold, assign Precedence `10`, link it to 
`Tier1_HelpDesk`, and verify the resultant policy via PowerShell.

CONSTRAINTS:
- Must be implemented via a Password Settings Object (PSO) in ADAC, not by modifying the Default Domain Policy.
- Policy must apply strictly to the `Tier1_HelpDesk` Global Security Group.
- Standard employees must remain unaffected by the 16-character requirement.

====================================================================================

### RESOLUTION

1. Logged into <code> ActiveDirectory-DC01 </code> and launched <code> Active Directory Administrative Center </code> (<code> dsac.exe </code>)
2. Navigated to <code> nexus (local) > System > Password Settings Container </code> and created a new Password Settings Object named <code> PSO_IT_Admins_Strict </code>
3. Configured Precedence <code> 10 </code>, a <code> 16 </code>-character minimum password length, <code> 24 </code>-password history, <code> 60 </code>-day maximum password age, and an account lockout threshold of <code> 3 </code> invalid attempts
4. Linked <code> PSO_IT_Admins_Strict </code> directly to the <code> IT_Admins_SG </code> Global Security Group under <code> Directly Applies To </code>
5. Executed <code> Get-ADUserResultantPasswordPolicy </code> in PowerShell to verify policy inheritance on privileged vs. standard accounts

### VERIFICATION

*Running `Get-ADUserResultantPasswordPolicy` on `ActiveDirectory-DC01` confirms that members of `IT_Admins_SG` inherit `PSO_IT_Admins_Strict` (`MinPasswordLength: 16`, `LockoutThreshold: 3`), while standard users outside the group return no PSO override and remain governed by the Default Domain Policy*

<img width="941" height="372" alt="image" src="https://github.com/user-attachments/assets/5033fa3f-a252-4163-9aab-502a5857ddfe" />

### SUPPORT TICKET CLOSED

====================================================================================

TICKET ID: INC-2026-11822                                  PRIORITY: High
STATUS: CLOSED                                             CATEGORY: Identity & Access Governance
ASSIGNED TO: System Administrator                          SYSTEM: Active Directory Administrative Center (ADAC)

====================================================================================

 ## PHASE 5: INFRASTRUCTURE REDUNDANCY & CORE REPLICATION

In Phase 5, the `nexus.local` domain eliminates single points of failure by introducing a secondary replica Domain Controller (`ActiveDirectory-DC02`). Deploying a redundant Domain Controller and DNS server on the `VMnet2` segment establishes multi-master Active Directory replication, guaranteeing uninterrupted authentication, directory lookups, and Group Policy delivery during maintenance windows or primary server outages.

1. Provisioned a second Windows Server virtual machine on the isolated <code> VMnet2 </code> network segment and renamed the host to <code> ActiveDirectory-DC02 </code>
2. Configured a static IPv4 address on <code> ActiveDirectory-DC02 </code> and pointed its Preferred DNS server to <code> ActiveDirectory-DC01 </code> (with loopback <code> 127.0.0.1 </code> as Alternate DNS)
3. Installed the <code> Active Directory Domain Services </code> role via Server Manager and promoted <code> ActiveDirectory-DC02 </code> as an additional Domain Controller and Global Catalog server in the existing <code> nexus.local </code> domain
4. Opened <code> Active Directory Sites and Services </code> (<code> dssite.msc </code>) and forced an immediate topology replication check between <code> ActiveDirectory-DC01 </code> and <code> ActiveDirectory-DC02 </code>
5. Executed <code> repadmin /replsummary </code> to confirm bidirectional multi-master replication health with zero failures

 <details>
  <summary> <h3> SCREENSHOTS </h3>  </summary>
   <img width="958" height="411" alt="image" src="https://github.com/user-attachments/assets/eff51c36-d726-4212-80dc-38b39382e787" />
</details>

### VERIFICATION

*Running `repadmin /replsummary` confirms healthy bidirectional replication between `ActiveDirectory-DC01` and `ActiveDirectory-DC02` with `0` errors across all directory partitions, and newly created AD objects sync automatically between both controllers*

<img width="956" height="394" alt="image" src="https://github.com/user-attachments/assets/cdaba292-8ecb-416f-9c5b-146fa65b4912" />
<img width="956" height="418" alt="image" src="https://github.com/user-attachments/assets/a7943390-7db4-4467-a3cd-22d8e569bfff" />

## PHASE 6: CYBERSECURITY SIEM AUDITING

In Phase 6, the `nexus.local` Active Directory infrastructure is integrated with a centralized Security Information and Event Management (SIEM) platform deployed on Ubuntu Server (`VMnet2`). By installing Wazuh on Ubuntu and deploying the Wazuh Agent onto `ActiveDirectory-DC01`, real-time Windows Security Event Logs—including authentication successes (`Event ID 4624`), failed logon attempts (`Event ID 4625`), and directory modifications—are streamed and indexed for centralized threat hunting and security auditing.

### RESOLUTION

1. Provisioned an Ubuntu virtual machine on the isolated <code> VMnet2 </code> network segment with a static IPv4 address and verified bidirectional connectivity with <code> ActiveDirectory-DC01 </code>
2. Installed the all-in-one <code> Wazuh </code> SIEM stack (Wazuh Indexer, Server, and Dashboard) on Ubuntu and verified web console access over HTTPS
3. Deployed and registered the Windows <code> Wazuh Agent </code> onto <code> ActiveDirectory-DC01 </code> via elevated PowerShell and started the <code> WazuhSvc </code> background service
4. Verified that <code> ActiveDirectory-DC01 </code> registered with an <code> Active </code> heartbeat inside the Wazuh Agent management console
5. Simulated failed domain authentication attempts on <code> ActiveDirectory-DC01 </code> to validate real-time Windows Security Event Log ingestion and SIEM alerting

 <details>
  <summary> <h3> SCREENSHOTS </h3>  </summary>
  <img width="919" height="406" alt="image" src="https://github.com/user-attachments/assets/efbb163f-2969-430e-a4f2-39d69b27927f" /> <br> <br>
  <img width="919" height="398" alt="image" src="https://github.com/user-attachments/assets/cde3d464-c99b-43f8-a651-7ee5331bf63d" /> <br> <br>
  <img width="953" height="392" alt="image" src="https://github.com/user-attachments/assets/451dfef4-f74f-4da1-ac00-736d6deac20f" /> <br> <br>



</details>

### VERIFICATION

*Inspecting the `Threat Hunting` / `Security Events` console inside the `Wazuh Dashboard` confirms active log ingestion from `ActiveDirectory-DC01`, accurately indexing Windows Security `Event ID 4625` (failed logon attempts) and `Event ID 4624` (successful authentications) with full source host, account, and timestamp telemetry*

 <img width="919" height="398" alt="image" src="https://github.com/user-attachments/assets/cde3d464-c99b-43f8-a651-7ee5331bf63d" /> <br> <br>

 <img width="953" height="392" alt="image" src="https://github.com/user-attachments/assets/451dfef4-f74f-4da1-ac00-736d6deac20f" /> <br> <br>

 <img width="953" height="410" alt="image" src="https://github.com/user-attachments/assets/3122265c-839e-48e5-b4b3-981aef817e86" />

 <img width="952" height="404" alt="image" src="https://github.com/user-attachments/assets/78642282-8f96-4934-91fa-3fe2124a7215" />



