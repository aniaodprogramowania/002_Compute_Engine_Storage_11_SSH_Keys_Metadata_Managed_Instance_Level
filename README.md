<p align="center">
  Google Cloud Platform — Metadata-Managed SSH Keys (Instance-Level)
</p>

---

## Step-01: Introduction

When working with **Google Compute Engine (GCE)**, Secure Shell (SSH) access is a core part of how engineers and administrators manage Linux virtual machines (VMs).  
Google Cloud provides multiple ways to handle SSH authentication, each with its own use case and security implications.

Understanding these methods is **essential for DevOps engineers** and a key topic in the **Google Associate Cloud Engineer (GACE)** exam.

---

### SSH Access Management in Google Cloud

Google Cloud supports several approaches for managing SSH connections:

1. **Metadata-Managed SSH Connections**
   - **Automatically Configured at Project Level:**  
     Google Cloud automatically generates and manages temporary SSH keys when users connect via the Console or `gcloud compute ssh`.  
     This is convenient for quick, short-lived access — for example, during testing or troubleshooting.
   - **Manually Managed via Metadata:**  
     Users or administrators can manually generate SSH key pairs and upload the **public key** to **project or instance metadata**.  
     This allows persistent, controlled access using static SSH keys.
   - **Instance-Level SSH Keys:**  
     Keys applied only to a specific VM instance.  
     These override project-level metadata and are ideal when you want to restrict access to individual VMs.

2. **OS Login-Managed SSH Connections (Recommended)**  
   This method integrates **Identity and Access Management (IAM)** with SSH access.  
   Each user’s Linux account and SSH authorization are tied directly to IAM permissions, providing a more secure, auditable, and centrally managed authentication model.  
   OS Login is the preferred solution in enterprise and production environments.

---

### Focus of This Section

In this section, we’ll focus on **Instance-Level Metadata-Managed SSH Keys**.  
You will learn how to:

- Manually generate SSH key pairs (private and public)  
- Upload the public key to an individual VM instance  
- Block project-wide SSH access to enforce tighter control  
- Connect securely to the VM using your custom key  

This approach demonstrates fine-grained SSH management and helps you understand **how metadata-based authentication works at the VM level** — an important concept for both day-to-day DevOps work and the **GACE certification exam**.

---

## Step-02: Create SSH Keys Manually — Public and Private Key

Before adding SSH access to a specific VM, you first need to create your own SSH key pair locally.

For more context, review the [Risks of Manual Key Management](https://cloud.google.com/compute/docs/instances/adding-removing-ssh-keys#risks).

```
# Switch to or create your working directory
cd ssh-keys

# Generate SSH Keys
ssh-keygen -t rsa -f ssh-keys-instance-level -C ania2

# File Names
# SSH Private Key: ssh-keys-instance-level
# SSH Public Key:  ssh-keys-instance-level.pub

# Restrict access to your private key so that only you can read it
chmod 400 ssh-keys-instance-level

# View and copy the public key content
cat ssh-keys-instance-level.pub
```
---

## Step-03: Upload Custom SSH Public Key and Username to VM Instance

In this step, you’ll add your **public SSH key** to the metadata of a single VM instance.  
This gives you fine-grained control — only the specified user (and key) will be able to access this VM.

---

### Procedure

1. Open the **Google Cloud Console**.  
   Navigate to:  
   **Compute Engine → VM Instances → vm1 → Edit**

2. Scroll down to the **SSH Keys** section.

3. Check the box **“Block Project-wide SSH Keys”**  
   - This disables any SSH keys stored at the **project level**, ensuring that only **instance-level** keys can access this VM.

4. Click **“Add Item”**.

5. Open your local key file and copy its contents:
   ```
   cat ssh-keys-instance-level.pub
   ```
6. Paste the public key content into the text box in the Console.
7. Click Save.
8. Wait a few seconds, then refresh the page.

---

## Step-04: Connect Using Your Local Desktop Terminal/ Google CLI

Once your SSH key has been added to the **instance-level metadata**, you can connect to your VM directly from your **local terminal** using the private key you generated earlier.

---

### Procedure

1. **Open your terminal** (macOS Terminal, PowerShell, Linux shell or Google CLI).  
2. **Navigate to the directory** where your SSH keys are stored:
   ```
   cd ssh-keys
   ```
3. Connect to your VM using the private key file:
     ```
   ssh -i ssh-keys-ania2 ania2@<External_IP>
   ```

### Verification

If the connection is successful, you’ll see a terminal prompt similar to: ania2@vm1:~$


This indicates that:

- Your **private key** authenticated successfully.  
- The **instance-level public key** was recognized from the metadata.  
- You now have **SSH access** to your VM in project **`ania-levelup`**.

### Result

After saving and refreshing the page, you should now see a new **SSH key entry** listed under the VM’s SSH keys section.  
The entry will be associated with the user **`ania2`**.

This confirms that your **public key** has been successfully added to the **instance-level metadata** of the VM.  
From now on, only this specific key (and user) can access the instance — assuming project-wide keys are blocked.

---

### Key Points

- **Instance-level SSH keys** always **override** project-level keys.  
- Enabling **“Block Project-wide SSH Keys”** ensures that **only explicitly added users** can connect to this VM.  
- This approach provides **granular access control** and is considered a **best practice for production or restricted environments** within the project **`ania-levelup`**.

---

