=# Why we chose this Red Hat lab setup

Our project studies CVE-2000-0573, a format string vulnerability in the WU-FTPD file-transfer server. We chose Red Hat Linux 6.2 because we could identify the installed server package precisely and compare it with Red Hat's published fix. Both packages carry the upstream version `2.6.0`, so the Red Hat release number at the end matters.

| Package | What it identifies |
|---|---|
| `wu-ftpd-2.6.0-3` | The package installed on our VM. |
| `wu-ftpd-2.6.0-14.6x` | The fixed Red Hat 6.2 package listed in advisory RHSA-2000:039-02. |

[Red Hat security advisory, June 23, 2000](https://lwn.net/2000/0629/a/rh-wuftpd.php3) · [Step-by-step setup guide](qemu-redhat-setup.md)

## Host and virtual hardware

| Choice | Why we chose it |
|---|---|
| QEMU on Windows | Our laptops run Windows. QEMU let us present hardware that the older Red Hat installer could recognize. We recorded QEMU 11.1.0 so teammates can compare versions when troubleshooting. |
| Ubuntu in WSL 2 | WSL gave us a Linux terminal outside the guest. That distinction matters when documenting whether a connection came from inside Red Hat or from another environment. |
| English i386 installation ISO | This disc installs the 32-bit Intel-compatible release we wanted to study. The archive also contains separate source and documentation discs. |
| Emulated PC, Pentium CPU, and TCG | These settings gave the installer a consistent processor and motherboard configuration. TCG executes the guest CPU instructions in software. |
| 128 MiB RAM and a 4 GB IDE disk | These values worked for our text installation. Red Hat recognized the IDE disk as `hda`. |
| QCOW2 disk image | The whole guest disk lives in one file that can grow as data is written. After shutdown, we can copy it to preserve a working installation. |
| One-time CD boot | The first boot starts the installer. Later launches use the installed hard disk, so teammates can resume with their files and settings intact. |

[QEMU system options](https://www.qemu.org/docs/master/system/invocation.html)

## Installer, partitions, and boot loader

We used the text installer because the guest would be administered from its console. **Custom** installation let us choose the server packages, and **Disk Druid** showed all three partitions on one screen. We initialized the partition table because we had just created an empty virtual disk.

| Partition | Why we chose it |
|---|---|
| `/boot` — 16 MB, Linux native | Keeps the kernel and boot files near the beginning of the disk for the BIOS and boot loader. |
| Swap — 128 MB, no mount point | Gives Linux disk space it can use when memory is tight. We chose the same size as guest RAM. |
| `/` — Linux native, grow to fill | Holds the operating system, applications, and logs. Giving it the remaining space kept the layout simple. |

We formatted `/boot` and `/`, installed LILO in the master boot record of the virtual disk, and kept `linux` as its default entry. Red Hat was the only operating system on that disk. We kept LILO's linear disk-addressing option and skipped the optional rescue floppy because we retained the installation ISO and could back up the powered-off disk.

### Why `noapic` appears in the guide

During an early boot, Red Hat repeatedly printed `hda: lost interrupt` while detecting the disk. Entering `linux noapic` at the LILO prompt let our guest reach login. We then saved `append="noapic"` in `/etc/lilo.conf`, applied the change with `/sbin/lilo`, and verified that the guest booted without manual input.

That sequence is why the setup guide presents `noapic` as troubleshooting for a specific symptom. **Shift+O** is simply the `vi` command we used to insert the setting on its own line.

## Accounts, peripherals, and packages

These are the team's recommended installer settings. The recorded package and login checks appear below.

| Choice | Reason |
|---|---|
| English and a keyboard layout matching the laptop | Matching the layout makes passwords, quotes, and command punctuation easier to enter correctly. |
| Hostname `wuftpd-lab`, local timezone, hardware clock in UTC | The hostname identifies the guest in prompts and logs. The timezone controls the time displayed in the console. |
| Generic three-button PS/2 mouse, three-button emulation off | This matches the emulated mouse. The console-based work also remains usable from the keyboard. |
| Regular local account and a separate root password | A regular account handles routine use. Root handles system configuration and shutdown. |
| Shadow passwords and local authentication | Local accounts covered this standalone guest. The historical installer also offered MD5 password hashing, which is obsolete today. |
| Anonymous FTP Server | Provides the service and anonymous access used in our local FTP login check. |
| Networked Workstation and Development groups | These provide network utilities and tools for the team's planned code analysis. Specific tools can be checked individually when needed. |
| Desktop, dial-up, and multimedia groups omitted | The VM's role was to run a console-administered FTP service. It had no desktop, modem, or audio requirement. |

[Red Hat Linux 6.2 installation guide](https://legacy.redhat.com/pub/redhat/linux/6.2/en/doc/RH-DOCS/pdf/rh62ig.pdf)

## Why we changed the network adapter

We installed Red Hat with `-nic none`. That was enough for an initial FTP check because a client and server running inside the same guest can communicate through `127.0.0.1`.

When we wanted to reach the guest from WSL, we needed a virtual network card. During our first networked attempt with `rtl8139`, we saw only the loopback address in Red Hat. With QEMU's `ne2k_pci` adapter, Red Hat recognized a **Realtek RTL-8029(AS)** card and offered to configure it. We selected **BOOTP/DHCP**, and the guest reported `10.0.2.15` on `eth0`.

### Why three addresses appear in our notes

| Address in our lab | What it means |
|---|---|
| `127.0.0.1` | Loopback inside Red Hat. Connecting here checks whether the FTP server answers a client running in the same VM. |
| `10.0.2.15` | The address QEMU assigned to Red Hat's virtual network card. Seeing it on `eth0` confirmed that the guest received a network configuration. |
| `172.19.112.1:2121` | The Windows address and TCP port used by the WSL client in our forwarding configuration. Each teammate should read the gateway from their own WSL routing table. |

The forwarding rule sends a TCP connection arriving at the Windows gateway on port `2121` to FTP port `21` inside Red Hat. A teammate checking that path should look for the FTP server's `220` greeting in the **WSL terminal**. A ping uses a different protocol and cannot verify this TCP forwarding rule.

## What the team verified

| Recorded observation | What it established |
|---|---|
| Red Hat reached login after a normal reboot. | The saved disk and LILO configuration booted successfully. |
| RPM returned `wu-ftpd-2.6.0-3` and `anonftp-3.0-3`. | We identified the exact installed packages and could compare the server build against the advisory. |
| An anonymous login to `127.0.0.1` returned `230 Guest login ok`. | The FTP service accepted an anonymous client inside Red Hat. |
| A line sent through the guest's virtual serial port appeared in WSL. | We observed guest output in WSL through a separate serial connection. |
| Red Hat reported `10.0.2.15` after we selected DHCP. | The guest received an address on its virtual network card. |

**Still to document:** A `220` FTP greeting captured in WSL would confirm the complete forwarded connection. The evidence above establishes the installed package version, local FTP behavior, and guest network configuration. Reproduction of CVE-2000-0573 remains unverified.