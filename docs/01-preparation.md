# 1. Prepare before installation

This checklist helps you get ready to install Ubuntu Server. The installation process can erase data from the selected disk, so stop and double-check the target computer and drive before proceeding.

## Decide what you are building

- [ ] Write down the main purpose of the server, such as learning, file storage, or hosting a service.
- [ ] Decide whether Ubuntu Server will run on physical hardware or in a virtual machine.
- [ ] Check that the selected machine meets the requirements for the Ubuntu Server release you plan to install.
- [ ] Confirm that you are allowed to use and erase the selected computer and disk.

## Prepare your equipment

- [ ] Computer or virtual machine for the server
- [ ] Reliable network connection, preferably wired for the initial setup
- [ ] USB flash drive if installing on physical hardware
- [ ] A separate computer to download the installer and create the installation USB
- [ ] Monitor and keyboard for the first installation, unless your hardware has a documented remote console

## Protect your data

- [ ] Back up any files you need from the target computer.
- [ ] Confirm the backup can be opened from another device.
- [ ] Identify the exact disk that may be erased.
- [ ] Disconnect storage devices that are not part of the installation, where practical.

## Get the installer

Download the Ubuntu Server image from the [official Ubuntu Server download page](https://ubuntu.com/download/server). Follow the current official instructions to create installation media. Do not use an image from an untrusted download site.

## Plan account and network details

- [ ] Choose a hostname that does not reveal personal information.
- [ ] Choose a username and prepare a strong, unique password.
- [ ] Decide how you will access the server after installation.
- [ ] Keep passwords and recovery information in a secure password manager.
- [ ] Do not publish passwords, private keys, public IP addresses, or home network details in screenshots or issues.

## Before continuing

Read the [official Ubuntu Server installation guide](https://ubuntu.com/server/docs/tutorial/basic-installation/). Disk selection and partitioning can permanently erase data. If a screen or choice differs from the current official guide, stop and check the official documentation before proceeding.

## Screenshot to add

Add a screenshot of the equipment or preparation checklist here after removing personal details. Save the image under `images/` and embed it like this:

```markdown
![Preparation checklist example](../images/preparation-checklist.png)
```
