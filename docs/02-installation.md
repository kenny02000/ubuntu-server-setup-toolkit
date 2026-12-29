# 2. Install Ubuntu Server

This walkthrough covers a standard 64-bit computer or virtual machine. Installer wording can vary by Ubuntu release, so check the linked official guide if a screen looks different.

> **Important:** Choosing a disk and confirming storage changes can erase the data on that disk. Back up files you need first. If you are unsure which disk is the target, stop before confirming storage.

## What you need

- A computer or virtual machine for the server
- A second computer with internet access
- A USB drive for a physical installation
- A wired network connection if available
- A monitor and keyboard for the first setup, unless you have a documented remote console

For a virtual machine, attach the Ubuntu Server ISO as a virtual DVD instead of making a USB drive.

## Step 1: Download Ubuntu Server

1. Open the [official Ubuntu Server download page](https://ubuntu.com/download/server).
2. Choose the release you intend to install and download the **server install image** (ISO).
3. Note the release name and version. Add them to the test record at the bottom of this guide after you test these instructions.

Use Ubuntu's official download page. Do not use an ISO from an untrusted download site.

## Step 2: Make installation media

For a physical computer, create a bootable USB drive from the downloaded ISO. Follow Ubuntu's current [bootable USB instructions](https://documentation.ubuntu.com/desktop/en/latest/how-to/create-a-bootable-usb-stick/), choosing the instructions for the computer you use to prepare the drive.

The process erases the USB drive. Check that it contains no files you need before writing the ISO.

For a virtual machine, use the virtualisation software's settings to attach the ISO to the virtual optical drive.

**Screenshot to add:** The ISO download page or USB creation app, with account details and unrelated drives hidden. Save your own screenshot as `images/01-install-media.png`.

## Step 3: Start the installer

1. Back up the target computer and check which physical drive will be used.
2. Insert the USB drive, then restart the target computer.
3. Open its boot menu and choose the USB drive. The key varies by manufacturer. Common keys include **Esc**, **F2**, **F10**, or **F12**. Follow the message shown during startup or the computer manufacturer's guide.
4. For a virtual machine, start it with the ISO attached.
5. When the Ubuntu Server installer starts, choose the language and keyboard layout. Install the installer update if it offers one.

If the computer starts its old operating system instead, restart and choose the USB drive from the boot menu.

**Screenshot to add:** The installer language or keyboard screen. Save as `images/02-installer-start.png`.

## Step 4: Configure network and installer sources

1. If a wired network is available, leave the automatic network setting in place while the installer detects it.
2. If networking fails, check the cable and router connection. You can continue without networking in some setups, then configure networking after installation.
3. Leave the proxy blank unless your network administrator gave you proxy details.
4. Keep the default Ubuntu package mirror unless you have a reason to change it.

The screen labels may differ between releases. If a choice does not match the official instructions, pause and check the [Ubuntu Server installation guide](https://ubuntu.com/server/docs/tutorial/basic-installation/).

## Step 5: Choose the installation disk

1. At the storage screen, identify the intended installation disk by its listed size and model.
2. The guided **use an entire disk** option is the simplest path for a dedicated server. It erases the selected disk.
3. Do not select a disk containing files you need. If the correct target is unclear, cancel or stop the installation and check before continuing.
4. Review the storage summary. Confirm only when it names the intended disk and you have a backup.
5. If disk encryption is offered and you choose it, save the passphrase in a secure place. Losing it can make the data inaccessible.

Do not follow these steps on a computer where you want to keep the existing operating system or data. Use the manual storage option only if you understand the partition plan.

**Screenshot to add:** The storage summary before confirmation. Hide drive serial numbers and other private information. Save as `images/03-storage-summary.png`.

## Step 6: Create the server account

Enter the requested profile details:

- Your name or a label for the administrator account
- A short server hostname
- A username
- A strong, unique password

Avoid using the same password as your email or other accounts. Keep the password private and do not include it in screenshots, documentation, or GitHub issues.

**Screenshot to add:** The profile setup screen with all personal details blurred. Save as `images/04-profile-setup.png`.

## Step 7: Optional SSH and additional software

If you need to administer the server remotely:

1. Select the option to install **OpenSSH server**.
2. Add a public SSH key only if you already know how to use SSH keys.
3. Never share or upload a private SSH key.

If you do not need remote access yet, leave SSH unselected. You can set it up later using the official Ubuntu documentation. Skip optional server snaps unless you know which service you want to install.

## Step 8: Install and restart

1. Review the final summary.
2. Start the installation and wait for it to finish.
3. Choose **Restart** when prompted.
4. Remove the USB drive when the installer tells you to, then press Enter if requested.
5. Sign in with the username and password created during setup.

If the installer reports an error, record the exact message without passwords or private details, then check the official documentation before retrying.

## Step 9: Confirm the installed system

After signing in, run:

```bash
cat /etc/os-release
```

Check that the output names the Ubuntu release you intended to install. Then refresh the package list and install available updates:

```bash
sudo apt update
sudo apt upgrade
```

Enter your account password if asked. Review the package changes and confirm when ready. Restart if Ubuntu tells you that a restart is needed.

## If something goes wrong

- **The USB does not appear in the boot menu:** Recreate the USB using Ubuntu's instructions, try another USB port, and check the device manufacturer's boot-menu instructions.
- **The installer cannot connect to the network:** Check the cable and router. You can continue in some cases, then configure the network after installation.
- **You are unsure about the disk or storage summary:** Stop before confirming. Recheck the disk size and model and make sure your backup is available.
- **The screens differ from this guide:** Check the [official Ubuntu Server guide](https://ubuntu.com/server/docs/tutorial/basic-installation/) for your release.

## Test record

The installation walkthrough was tested successfully on 29 December 2026 by the project maintainer on a PC and by a friend in a virtual machine.

- Ubuntu Server release tested: **Tested and working (release number not recorded)**
- Test environments: **Project maintainer's PC; friend's virtual machine**
- Steps or screenshots that need correction: **Add findings here**

Retest the guide when a new Ubuntu Server release changes the installer screens or choices.
