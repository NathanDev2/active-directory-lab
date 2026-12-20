# Troubleshooting

Common problems in this lab, with the usual cause and the fix.

## Quick checks

| Command | Where | Shows |
|---|---|---|
| `nslookup drewdomain.local` | Client | Whether DNS finds the domain |
| `gpresult /h report.html` | Client (admin) | Which policies applied |
| `Get-Service WazuhSvc` | Client | Whether the agent is running |
| `Get-Content -Force '\\drewdomain.local\SysVol\drewdomain.local\Policies\{GPO-ID}\Machine\Scripts\scripts.ini'` | Client | Which script the policy runs |

## Domain and joining

| Problem | Cause | Fix |
|---|---|---|
| "Domain could not be found" when joining | Client is not using the DC for DNS | Set the client's DNS to 10.0.0.11 only |
| "Can't join this domain" | Regular users cannot join PCs | Join with `DREWDOMAIN\Administrator` |
| "Domain account couldn't be found" after joining | The who-will-use-this-PC step needs a real AD user | Enter an existing domain user from your OU |
| Domain stops working after a reboot | The server's IP changed | Use a static IP on DC01 and a reservation on the router |

## Group Policy startup script

| Problem | Cause | Fix |
|---|---|---|
| Script never runs, Event 1130 in the System log | The script list points at a folder, or at a file clients cannot reach | Check `scripts.ini`. `CmdLine` must end in the file name, for example `install-wazuh.bat` |
| Script "runs" in 5 seconds but nothing installs | The `.bat` in the policy folder is empty or old | Edit it through **Show Files** so it is saved in the policy's Startup folder |
| Browse in the Add dialog shows the wrong folder | Browse does not copy files | Put the file in the policy folder first (Show Files), then Add it |
| `gpresult /r` shows nothing applied | Plain text output can be misleading | Use `gpresult /h report.html` |
| Policy not applying to computers | Missing permissions | In the GPO's Delegation tab, give Authenticated Users Read and Apply group policy |
| PowerShell command fails inside the `.bat` | A `.bat` runs in cmd | Wrap it in `powershell.exe -Command "..."`, or use the PowerShell Scripts tab with a `.ps1` file |

Useful Event Viewer log: **Applications and Services Logs > Microsoft > Windows > GroupPolicy > Operational**. Event 4018 means a startup script started, 5018 means it finished.

## Wazuh agent

| Problem | Cause | Fix |
|---|---|---|
| Installed but not showing in the dashboard | Service not started | Run `NET START Wazuh` (the installer does not start it) |
| `Get-Service Wazuh` returns nothing | The service name is `WazuhSvc` | Use `Get-Service WazuhSvc` |
| Agent cannot connect, manager address is `0.0.0.0` | `WAZUH_MANAGER` was missing or mistyped | Uninstall the agent and reinstall with the right address |
| Reinstall does nothing | Windows still has the old install registered | Uninstall from Settings > Apps first. Do not just delete the folder. If a stale service remains, run `sc.exe delete WazuhSvc` |
| Silent install does nothing | PowerShell was not run as administrator | Open PowerShell as administrator |
| Same agent name already exists | Old registration in Wazuh | Delete the old agent in the dashboard, then reinstall |
| Agent cannot enroll | Firewall on the Wazuh server | Allow ports 1514 and 1515 in UFW |

## VirtualBox

| Problem | Cause | Fix |
|---|---|---|
| `VERR_PATH_NOT_FOUND` when starting a VM | VM is stored in a OneDrive-synced folder | Keep VMs in `C:\VMs` |
| Copy and paste does not work | Guest Additions missing or not active | Install Guest Additions, restart the VM, then **Devices > Shared Clipboard > Bidirectional** |
| Ctrl+Alt+Del opens the host's menu | The key goes to the host | Use **Right Ctrl + Delete** in the VM |
