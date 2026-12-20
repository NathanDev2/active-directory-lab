# Active Directory Home Lab

This project consists of an Active Directory domain running in VirtualBox with one domain controller, two domain-joined Windows 11 PCs, and a Group Policy that installs a Wazuh security agent on every PC automatically.

This lab builds on my earlier [SOC home lab](https://github.com/NathanDev2/home-lab-soc). I reuse the Wazuh server from that project, so the agents on these domain PCs report to the same server.

<img width="2400" height="1400" alt="ad_lab_architecture" src="https://github.com/user-attachments/assets/d2af5740-260a-44b5-a12e-de1476480278" />

## What this lab does

- Runs a domain on Windows Server 2022
- Organizes users into OUs 
- Joins Windows 11 PCs to the domain
- Uses Group Policy to push software to every PC automatically, with no manual installation
- Shows each PC as an active agent in Wazuh

## Lab Specs

| Item | Used here |
|---|---|
| Host PC | Windows 11, 32 GB RAM, VirtualBox |
| Server ISO | Windows Server 2022 Standard (evaluation) |
| Client ISO | Windows 11 Enterprise (evaluation) |
| Wazuh server | Ubuntu at 10.0.0.10 (see the SOC lab) |

## What I did

### 1. Create the Domain Controller virtual machine

I created a virtual machine in VirtualBox to act as the domain controller, running Windows Server 2022 with the network adapter set to bridged so it works on my own network"
### 
2. Install Windows Server and set a static IP

After installing Windows Server 2022, I renamed the PC to be `DC01`, the first domain controller. Afterwards I configured it a static IP, subnet mask, gateway, and set the DNS to the loopback address, so the server uses itself for the DNS.

| Setting | Value |
|---|---|
| IP address | 10.0.0.11 |
| Subnet mask | 255.255.255.0 |
| Gateway | 10.0.0.1 |
| Preferred DNS | 127.0.0.1 (the server uses itself) |

### 3. Turn the server to a domain controller

In Server Manager, I add the **Active Directory Domain Services** role, then promote the server to a new forest named `drewdomain.local` where the domain is the root of the forest. A restart is required afterwards.

<img width="1017" height="846" alt="server-promoted-to-dc" src="https://github.com/user-attachments/assets/c8cfa6b8-9879-4174-ad8e-eecc2f5e4a40" />

### 4. Create OUs and users

In Active Directory Users and Computers, I created the OU structure and added a test user to each OU. I only use two clients in this (one per OU). Below shows how it would look for multiple OUs and multiple users.

```
drewdomain.local
└── Staff
    ├── IT
    │   ├── User 1
    │   ├── User 2
    │   └── User 3
    └── Teachers
        ├── User 4
        ├── User 5
        ├── User 6
        └── ... User N
```

### 5. Build the Windows 11 clients

I created two VMs named `CLIENT01` and `CLIENT02`, each with 4 GB of RAM, 2 CPUs, a 60 GB disk, and a bridged network adapter. After configuring the hardware, I installed Windows 11 Enterprise on both and created a local admin account during setup. Then I pointed each client's DNS at the domain controller, `10.0.0.11`, so they could find the domain.

### 6. Join the clients to the domain

On each client, I go to **Settings > Accounts > Access work or school > Connect > Join this device to a local Active Directory domain**. I then add the name of the domain name `drewdomain.local` and sign in with the domain Administrator account. Windows then asked for the user account to add (which was configured before hand in the domain controller), so I entered that given domain test user and picked the standard account type. After a restart, I signed in with that domain account.

### 7. Deploy the Wazuh agent with Group Policy

In Group Policy Management, I create a GPO named **Deploy Wazuh Agent**, link it to the domain, and add a computer startup script (**Computer Configuration > Policies > Windows Settings > Scripts > Startup**). Use **Show Files** to put `install-wazuh.bat` in the policy's own Startup folder, then add it to the list.

The script uses the install command that the Wazuh dashboard gives you when you add an agent, plus a few additions so it runs from a startup script. The additions are the `powershell.exe -NoProfile -ExecutionPolicy Bypass -Command` wrapper at the start (a `.bat` file runs in cmd, so PowerShell commands need it) and the `| Out-Null` at the end (so the install finishes before the next line runs). A second line then starts the agent service.

```bat
powershell.exe -NoProfile -ExecutionPolicy Bypass -Command "Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.5-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='10.0.0.10' | Out-Null"
NET START Wazuh
```

Here is what each part does.

| Part | Purpose |
|---|---|
| `powershell.exe -Command "..."` | A `.bat` file runs in cmd, so PowerShell commands need this wrapper |
| `Invoke-WebRequest ... -OutFile` | Downloads the Wazuh installer to the temp folder |
| `msiexec.exe /i ... /q` | Installs it silently |
| `WAZUH_MANAGER='10.0.0.10'` | Tells the agent where the Wazuh server is |
| `\| Out-Null` | Waits for the install to finish before the next line runs |
| `NET START Wazuh` | Starts the agent service (the installer does not start it) |

### 8. Restart a client and check

Restart the client. The startup script runs before sign-in, installs the agent and starts it. A minute or two later, check the service on the client.

```powershell
Get-Service WazuhSvc
```

> <img width="1051" height="992" alt="ps-wazuh-client01" src="https://github.com/user-attachments/assets/8a1d1c72-e9ec-4f91-aa23-0b9ba5c11f33" />
01 showing Get-Service WazuhSvc as Running

Then open the Wazuh dashboard. Both clients should show as **Active**.

<img width="1246" height="595" alt="wazuh-db-client01" src="https://github.com/user-attachments/assets/4b60a89f-7493-4006-9872-a5f08f5e3506" />

CLIENT02 was joined last and picked up the agent on its first restart, which confirms the policy works on a brand new PC.

<img width="1259" height="700" alt="wazuh-db-client02" src="https://github.com/user-attachments/assets/8d737079-f59b-4c88-9d94-2897bfff44be" />

## Skills practiced

- Building and configuring Windows Server and Active Directory
- Configuring DNS, static addressing and domain joins
- Creating OUs, users and Group Policy
- Automated software deployment with a batch startup script
- Connecting endpoints to a SIEM, with a batch startup script

## Troubleshooting

Common problems and fixes that can happen and some that I ran into (alot) are in [docs/troubleshooting.md](docs/troubleshooting.md).
