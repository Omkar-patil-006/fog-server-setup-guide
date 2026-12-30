# FOG Server Setup Guide for Beginners

How to set up a [FOG Project](https://github.com/FOGProject/fogproject) server in an office, with every step, command and source.

## Contents

1. [What is FOG?](#1-what-is-fog)
2. [Why use it in an office](#2-why-use-it-in-an-office)
3. [How it works](#3-how-it-works)
4. [What you need](#4-what-you-need)
5. [Installation](#5-installation)
6. [Network (DHCP) setup](#6-network-dhcp-setup)
7. [Capture and deploy an image](#7-capture-and-deploy-an-image)
8. [Problems and solutions](#8-problems-i-faced-and-how-they-were-solved)
9. [Sources](#9-sources)
10. [Final note](#10-final-note)

## 1. What is FOG?

FOG is a free, open-source computer imaging server. You prepare one computer, save a copy of its disk (an **image**), and copy that image to other computers over the network.

## 2. Why use it in an office

| Advantage | What it means for you |
|---|---|
| Saves time | Set up Windows or Linux and your software once, not on every PC |
| Consistency | Every PC starts with the same setup |
| No USB drives | PCs start (boot) from the network |
| Many PCs at once | Multicast sends one image to a group |
| Recovery | A broken PC can be re-imaged |
| Inventory | Registered PCs and their hardware details are listed in one place |
| Free | No licence fee for FOG itself. Your operating systems and software still need their own licences |

### Why I set up this server

I set up FOG so that our office computers can be installed from one prepared image over the network, instead of setting up each PC by hand. The aims are:

- **Less manual work** when preparing new PCs.
- **The same setup** on every PC.
- **Faster recovery** when a PC's software breaks.

## 3. How it works

1. A PC is told to boot from the network (PXE).
2. The DHCP server gives it an IP address and points it to FOG.
3. FOG sends a small boot program to the PC.
4. The PC registers, **captures** (uploads) an image, or **deploys** (downloads) one.

## 4. What you need

- A dedicated Linux server with a fixed IP address. This guide used Ubuntu.
- Enough disk space: (number of images × average image size) plus spare space.
- A wired network. Client PCs need at least 512 MB of RAM.
- `root` (administrator) access, and internet access for the install.
- Approval from your network administrator for DHCP changes.

Source: [System requirements](https://docs.fogproject.org/en/latest/installation/server/requirements/)

## 5. Installation

Source for this section: [Install FOG Server](https://docs.fogproject.org/en/latest/1.6/installation/server/install-fog-server/). That page is written for the 1.6 series; this guide used 1.8.1.30, so follow the installer's prompts where they differ.

**Step 1. Become root.** Installation needs full permission.

```bash
sudo -i
```

**Step 2. Install Git.** It downloads the FOG code.

```bash
apt-get update
apt-get -y install git
```

**Step 3. Download the stable version.**

```bash
cd /root
git clone -b stable https://github.com/FOGProject/fogproject.git
```

**Step 4. Run the installer.**

```bash
cd /root/fogproject/bin
./installfog.sh
```

- Server type: choose a normal (full) server, not a storage node.
- DHCP: answer **No** if your office already has a DHCP server.
- Firewall: the option to open ports does not configure raw `iptables` rules. The installer prints the commands instead. See the [firewall guide](https://docs.fogproject.org/en/latest/kb/how-tos/firewall/).

**Step 5. Update the database.** Answer `y` when asked and wait. Do not run the installer twice at the same time.

**Step 6. Log in.** Open `https://<server-ip>/fog/management`. The default login is `fog` / `password`. **Change the password immediately.**

A browser certificate warning is expected with FOG's own certificate. Check that the address is your server's before continuing.

**Step 7. Check the result.**

```bash
mysql fog -e "SELECT vValue FROM schemaVersion;"
systemctl is-active kea-dhcp4-server isc-dhcp-server dnsmasq
```

The first shows the database version (570 expected for 1.8.1.30). The second shows whether a DHCP service is running on this server.

## 6. Network (DHCP) setup

If your office router or server handles DHCP, set these two options there:

| Option | Value |
|---|---|
| 066 (next server) | FOG server IP address |
| 067 (boot file) for 64-bit UEFI | `secureboot/snponly-shimx64.efi` |
| 067 (boot file) for older BIOS PCs | `undionly.kpxe` |

Use the file names printed in your installer summary if they differ. A mix of BIOS and UEFI PCs needs rules for each type.

Source: [DHCP server settings](https://docs.fogproject.org/en/latest/1.6/installation/network-setup/dhcp-server-settings/)

## 7. Capture and deploy an image

> **Warning:** deploying an image **erases the target PC's disk**. Back up its files first, and test on a spare PC.

1. Prepare a reference PC with the operating system, updates and software. For Windows, turn off Fast Startup, and use Sysprep if the image will go to many PCs.
2. In the FOG web page, create an **Image** entry.
## 🖥️ FOG Login Page

<p align="center">
  <img src="Login-Page-Fog.png" alt="FOG login page" width="600"/>
</p>

<p align="center">
  <em>Figure: FOG web login page used in this project</em>
</p>

### Default login

| Username | Password |
|---|---|
| `fog` | `password` |

> **Important:** change this password immediately after your first login.
## 🖥️ FOG Dashboard

<p align="center">
  <img src="Dashboard.png" alt="FOG Dashboard" width="600"/>
</p>

<p align="center">
  <em>Figure: Here is the Fog Dashboard </em>
</p>
3. Boot the reference PC from the network and choose **Perform Full Host Registration and Inventory**.
4. In the web page, assign the image to that host.
5. Select **Basic Tasks → Capture**, then reboot the PC from the network.
6. Register a target PC, assign the same image, start a **Deploy** task and boot it from the network.

Menu names can differ between versions. Source: [Capturing your first image](https://wiki.fogproject.org/wiki/index.php?title=Booting_into_FOG_and_Capturing_your_first_Image) (an older wiki page)

## 8. Problems I faced and how they were solved

**Problem 1: schema update failed at step 41**
`Table 'fog.imagingLog' doesn't exist`. The database said version 40, but its tables did not match.
*What we did:* read the error log, checked the version, backed up the database, and compared old backups. None was clearly good.

**Problem 2: a command could not find a FOG file**
`grep: ... No such file or directory`. The file was not at the path we tried.
*Solution:* located the FOG source folder with `find`. It was `/root/fogproject`.

**Problem 3: HTTP 504 during the update**
The web server stopped waiting while the database was still working.
*Solution:* checked `SHOW FULL PROCESSLIST;`, waited, and raised the Apache timeout.

**Problem 4: update failed at step 33**
`Cannot truncate a table referenced in a foreign key constraint`. A linked table blocked an old update step.
*Solution:* with 0 hosts and 0 images, we used the fresh database method below. After this, the installer reached `Setup complete`.

**Problem 5: firewall was not configured automatically**
The installer skipped raw `iptables` rules and printed commands to run.
*Status:* still to be checked. Add only the rules your network needs, and make them persist after a reboot.

**Precaution: DHCP**
A second DHCP server can disrupt the office network. Keep FOG's DHCP off if your router or server already provides it.

To check whether the database is still working:

```bash
mysql -e "SHOW FULL PROCESSLIST;"
```

### Last resort: fresh database

> **Danger:** this deletes all FOG users, settings, hosts and image records. We used it only because we had **0 hosts and 0 images**. Never run it on a working server.

```bash
cd /root/fogproject &&
mysqldump --single-transaction fog > /root/fog-before-fresh-$(date +%F-%H%M).sql &&
printf 'Timeout 3600\nProxyTimeout 3600\n' > /etc/apache2/conf-available/zz-fog-timeout.conf &&
a2enconf zz-fog-timeout &&
systemctl reload apache2 &&
mysql -e "DROP DATABASE fog;" &&
./bin/installfog.sh
```

Do not switch between `dev-branch` and `stable` on the same database. We did, and it is the suspected (not proven) cause of our errors.

Source: [Database schema updates](https://docs.fogproject.org/en/latest/1.6/kb/troubleshooting/database-schema-update/)

## 9. Sources

- [FOG source code](https://github.com/FOGProject/fogproject)
- [Releases](https://github.com/FOGProject/fogproject/releases)
- [Official documentation](https://docs.fogproject.org/en/latest/installation/server/requirements/)

## 10. Final note

- Back up the database before any repair or upgrade.
- Stay on one branch (`stable`) for a server in use.
- A 504 does not always mean the update stopped. Check before rerunning.
- Test capture and deploy on a spare PC before using FOG on office computers.

### Status of this guide

Our installer run finished with `Setup complete`. Web login, database version, DHCP, capture and deploy have **not yet been verified** by us.
