# -WN10-SO-000250
# 🔐 Vulnerability Management Lab – WN10-SO-000100

**Title:** The Windows SMB Client Must Be Configured to Always Perform SMB Packet Signing  
**STIG ID:** WN10-SO-000100  
**Compliance Standards:** DISA STIG, NIST 800-53, HIPAA, PCI DSS  
**Lab Type:** Vulnerability Simulation → Tenable Scan → PowerShell Remediation → Compliance Verification  
**Tools Used:** Azure, Windows 10, PowerShell, Tenable.sc / Nessus

---

## 📋 Lab Objective

This lab demonstrates how to identify and remediate **SMB signing misconfiguration** on a Windows 10 system. The **WN10-SO-000100** control ensures SMB communications are protected against **man-in-the-middle (MITM)** attacks by enforcing packet signing.

### Goals:
- Provision and configure a Windows 10 VM in Azure  
- Simulate a vulnerable configuration using PowerShell  
- Detect the issue using Tenable STIG compliance scanning  
- Remediate the issue using a PowerShell registry change  
- Re-scan and confirm compliance  

---

## 📁 Table of Contents

1. [Azure VM Setup](#azure-vm-setup)  
2. [Vulnerability Simulation](#vulnerability-simulation)  
3. [Tenable Scan Configuration](#tenable-scan-configuration)  
4. [Initial Vulnerability Scan](#initial-vulnerability-scan)  
5. [Remediation via PowerShell](#remediation-via-powershell)  
6. [Post-Remediation Verification](#post-remediation-verification)  
7. [Security Rationale](#security-rationale)  
8. [Appendix: PowerShell Commands](#appendix-powershell-commands)

---

## ☁️ Azure VM Setup

### 🔹 Provision a Windows 10 VM in Azure

| Setting              | Value                        |
|----------------------|------------------------------|
| VM Name              | `Win10-STIGLab-SMBSigning`   |
| OS Image             | Windows 10 Pro (Gen 2)       |
| VM Size              | Standard D2s v3              |
| Resource Group       | `vm-lab-smbsigning`          |
| Region               | Closest to analyst           |

### 🔹 Credential Requirements

> ⚠️ **Avoid using weak or default credentials like `labuser/Cyberlab123!`**  
> ✅ Use strong, unique admin credentials compliant with NIST SP 800-63 password policy.

### 🔹 NSG (Network Security Group) Configuration

| Port | Protocol | Direction | Status  |
|------|----------|-----------|---------|
| 3389 | RDP      | Inbound   | ✅ Allow |
| 5985 | WinRM    | Inbound   | ✅ Allow (optional) |
| Any  | All      | Inbound   | ❌ Deny  |

### 🔹 VM Configuration

#### Disable Windows Firewall *(for lab testing only)*:
- Open `wf.msc` → Turn off Domain, Private, and Public firewalls

#### Enable Remote PowerShell Access:
```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name "LocalAccountTokenFilterPolicy" -Value 1 -Type DWord -Force
```

---

## ⚠️ Vulnerability Simulation

### 🔸 What You're Simulating

This vulnerability occurs when **SMB packet signing** is not enforced on the Windows SMB server, leaving it vulnerable to **session hijacking** or MITM attacks. You’ll simulate the misconfiguration by disabling this feature.

### 🔸 PowerShell to Simulate Non-Compliant State

```powershell
# Simulate vulnerability: Disable SMB signing requirement
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" `
  -Name "RequireSecuritySignature" -Value 0
```

> `0` = SMB signing is **not required** (non-compliant)  
> `1` = SMB signing is **enforced** (compliant)

📸 **Screenshot Placeholder:** `Screenshot_01_SMBSigning_Disabled_PowerShell.png`

---

## 🔍 Tenable Scan Configuration

### 🔸 Template: Advanced Network Scan

#### ✅ Basic Settings
- **Scan Name:** `STIG Compliance – SMB Signing`
- **Targets:** Public IP of the Azure VM

#### ✅ Discovery Settings
- Ping remote host  
- TCP full connect scan  
- NetBIOS and SMB scanning

#### ✅ Assessment Settings
- Enable:
  - **Remote Registry**
  - **Administrative Shares**
  - **Server Service**
- Set scan mode to **Thorough**
- Use **authenticated scan** with local admin credentials

#### ✅ Compliance Audit File
- Import and assign:  
  `DISA STIG – Microsoft Windows 10 v3r4.audit`

---

## 🧪 Initial Vulnerability Scan

After the scan runs, check the compliance findings:

| STIG Control        | WN10-SO-000100                    |
|---------------------|-----------------------------------|
| Description         | SMB packet signing not enforced   |
| Scan Result         | ❌ **Fail**                        |
| Detected Value      | `RequireSecuritySignature = 0`    |
| Required Value      | `RequireSecuritySignature = 1`    |

📸 **Screenshot Placeholder:** `Screenshot_02_Tenable_Vuln_Finding_BeforeFix.png`

---

## 🛠️ Remediation via PowerShell

### 🔸 Apply the Compliant Configuration

```powershell
# Enforce SMB packet signing to prevent MITM attacks
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" `
  -Name "RequireSecuritySignature" -Value 1
```

📸 **Screenshot Placeholder:** `Screenshot_03_PowerShell_Remediation_SMBSigningEnabled.png`

> ✅ **Reboot recommended** to ensure the change is applied and services reload.

---

## 🔁 Post-Remediation Verification

### 🔸 PowerShell Registry Check

```powershell
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" `
  -Name "RequireSecuritySignature"
```

**Expected Output:**
```
RequireSecuritySignature : 1
```

### 🔸 Tenable Rescan

After reboot and remediation:

| STIG Control        | WN10-SO-000100 |
|---------------------|----------------|
| Compliance Status   | ✅ **Pass**     |
| Registry Verified   | `RequireSecuritySignature = 1` |

📸 **Screenshot Placeholder:** `Screenshot_04_Tenable_AfterRemediation_Pass.png`

---

## 🔐 Security Rationale

### Why This Matters

Disabling SMB signing:
- Exposes the system to **MITM attacks**  
- Allows attackers to **intercept or modify SMB traffic**  
- Breaks compliance with key frameworks like STIG, PCI DSS, HIPAA

### Compliance References

| Standard       | Requirement Description                  |
|----------------|-------------------------------------------|
| **DISA STIG**  | WN10-SO-000100                            |
| **NIST 800-53**| SC-12, SC-23 (Message Integrity)          |
| **HIPAA**      | §164.312(e)(1) – Transmission Security    |
| **PCI DSS**    | Req. 4.1 – Secure Transmission Across Open Networks |

---

## 🧼 Post-Lab Cleanup

- ✅ **Reboot VM** to finalize registry changes  
- 🧹 **Delete resource group** to avoid charges:

```bash
az group delete --name vm-lab-smbsigning --yes --no-wait
```

- 🔐 **Remove stored Tenable credentials** from scan configurations

---

## 📎 Appendix: PowerShell Commands

| Purpose                  | Command |
|--------------------------|---------|
| Simulate Vulnerability   | `Set-ItemProperty -Path HKLM:\SYSTEM\...\LanmanServer\Parameters -Name RequireSecuritySignature -Value 0` |
| Apply Remediation        | `Set-ItemProperty -Path HKLM:\SYSTEM\...\LanmanServer\Parameters -Name RequireSecuritySignature -Value 1` |
| Verify Registry Setting  | `Get-ItemProperty -Path HKLM:\SYSTEM\...\LanmanServer\Parameters -Name RequireSecuritySignature` |
| Enable Remote PowerShell | `Set-ItemProperty -Path HKLM:\...\System -Name LocalAccountTokenFilterPolicy -Value 1` |

---

✅ **Lab Complete**

You've now completed the full vulnerability management lifecycle for **WN10-SO-000100**, including detection, remediation, and verification using enterprise-grade tools and secure PowerShell practices.

Explore more STIG controls in the `/labs/` directory.
