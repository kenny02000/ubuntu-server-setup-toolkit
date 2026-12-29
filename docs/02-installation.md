# 2. Install Ubuntu Server

This page is an outline for a beginner-friendly walkthrough. Follow the current [official Ubuntu Server installation guide](https://ubuntu.com/server/docs/tutorial/basic-installation/) for exact installer screens and choices.

## Walkthrough outline

1. Download the Ubuntu Server image from the [official download page](https://ubuntu.com/download/server).
2. Create installation media using the current Ubuntu instructions.
3. Start the target computer from the installation media, or boot the virtual machine from the image.
4. Follow the installer prompts for language, keyboard, network, storage, user, and optional software.
5. Carefully verify the target disk before confirming any storage changes. The selected disk may be erased.
6. Complete installation, remove installation media when prompted, and restart.
7. Sign in using the account created during installation.

## Add tested screenshots and notes

Before this walkthrough is treated as complete, test it against a current Ubuntu Server release and record:

- Release and date tested
- Physical machine or virtual machine used
- Any screen labels that differ from the official guide
- Choices made and why they were suitable for the test setup
- A screenshot for each major step, with private details removed

Do not publish screenshots that show passwords, recovery codes, private keys, personal names, or identifying network details.

## After installation

The first login, updates, SSH access, firewall configuration, backups, and other hardening steps will be covered in separate guides after they have been tested. Until then, use the current [Ubuntu Server documentation](https://ubuntu.com/server/docs/) for those tasks.
