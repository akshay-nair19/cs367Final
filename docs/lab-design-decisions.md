# Running Red Hat Linux 6.2 in QEMU on Windows

Our team used QEMU 11.1.0 on Windows to run Red Hat Linux 6.2 (Zoot). Ubuntu in WSL 2 provided a second terminal for checking connectivity.

**Already installed Red Hat?** Go straight to [Start the installed VM](#start-the-installed-vm). Your installation lives in `redhat62.qcow2`.

| Where to type | What happens there |
|---|---|
| Windows Command Prompt (`cmd.exe`) | Create the virtual disk and launch QEMU. |
| Red Hat console (the QEMU window) | Configure Red Hat, check its network address, and shut it down. |
| Ubuntu terminal (WSL 2) | Find the Windows gateway and check the forwarded FTP connection. |

See [Lab design decisions](lab-design-decisions.md) for the reasons behind these choices.

## First installation

### 1. Prepare the files on Windows

Install [QEMU for Windows](https://www.qemu.org/download/#windows). Open **Command Prompt** and check the installation:

```cmd
"C:\Program Files\qemu\qemu-system-i386.exe" --version
```

Create a folder for the VM:

```cmd
mkdir "%USERPROFILE%\wuftpd-lab"
cd /d "%USERPROFILE%\wuftpd-lab"
```

Place `redhat-6.2-i386.iso` in this folder. The [historical release archive](https://rpmfind.net/linux/redhat-archive/6.2/en/iso/i386/) also lists documentation and source discs. Choose the i386 installation ISO.

Create the virtual hard disk once:

```cmd
if not exist redhat62.qcow2 "C:\Program Files\qemu\qemu-img.exe" create -f qcow2 redhat62.qcow2 4G
```

The `if not exist` check preserves an existing disk with that name. The ISO is the installation CD. The QCOW2 file is the hard disk where Red Hat saves the operating system and your changes.

### 2. Start the installer

In **Windows Command Prompt**, from the lab folder, paste this as one line:

```cmd
"C:\Program Files\qemu\qemu-system-i386.exe" -machine pc -accel tcg -cpu pentium -m 128 -drive file=redhat62.qcow2,format=qcow2,if=ide -cdrom redhat-6.2-i386.iso -boot once=d -nic none
```

| Part of the command | Meaning |
|---|---|
| `"C:\Program Files\qemu\qemu-system-i386.exe"` | Starts QEMU's emulator for a 32-bit x86 PC. The quotes handle the space in `Program Files`. |
| `-machine pc` | Selects the emulated PC motherboard and chipset. |
| `-accel tcg` | Uses QEMU's software CPU emulator. |
| `-cpu pentium` | Presents a Pentium processor to Red Hat. |
| `-m 128` | Gives the VM 128 MiB of RAM. |
| `-drive file=redhat62.qcow2,format=qcow2,if=ide` | Attaches the saved disk file as an IDE hard drive. Red Hat sees it as `hda`. |
| `-cdrom redhat-6.2-i386.iso` | Inserts the installation ISO into the virtual CD drive. |
| `-boot once=d` | Boots from the CD on the first startup of this QEMU session. |
| `-nic none` | Runs the installer with the virtual network adapter disabled. |

### 3. Install Red Hat in the QEMU window

1. At the CD's `boot:` prompt, type `text` and press **Enter**.
2. Choose **Custom** installation, then **Disk Druid**.
3. Select the newly created virtual disk, `hda`. Initializing its partition table is appropriate for this empty disk. If you expected to boot an existing installation, stop here and use the startup command below.
4. Create the three partitions in the table.
5. Format the two Linux native partitions, `/boot` and `/`.
6. Install **LILO**, the boot loader, in the master boot record of `/dev/hda`. Keep `linux` as the default boot label.
7. Set the hostname to `wuftpd-lab` and choose a root password. For the package selection in our notes, choose **Anonymous FTP Server**, **Networked Workstation**, and **Development**.
8. Finish the installation and skip the optional rescue floppy.

| Mount point | Type | Size |
|---|---|---|
| `/boot` | Linux native | 16 MB |
| Leave blank | Linux swap | 128 MB |
| `/` | Linux native | Remaining space. Select **Grow to fill disk**. |

## Start the installed VM

Choose one startup mode per session. Both commands use the same saved disk. Close the previous QEMU session before opening the disk again.

### Offline startup

In **Windows Command Prompt**:

```cmd
cd /d "%USERPROFILE%\wuftpd-lab"
"C:\Program Files\qemu\qemu-system-i386.exe" -machine pc -accel tcg -cpu pentium -m 128 -drive file=redhat62.qcow2,format=qcow2,if=ide -nic none
```

This boots from the hard disk. If you see the **language selection and partitioning screens** again, you have reached the CD installer. Close QEMU before making disk changes, then use the command above. A **new network hardware** prompt during a networked boot is different. It lets you configure the adapter on the installed system.

### Networked startup for WSL

**1. Find the Windows gateway from WSL Ubuntu.** Our WSL installation used NAT networking. In the **Ubuntu terminal**, run:

```sh
ip -4 route show default
```

Our output was:

```text
default via 172.19.112.1 dev eth0 proto kernel onlink
```

The address after `via` is the one to use below. It can differ between laptops or change after a restart.

**2. Launch QEMU from Windows Command Prompt.** If your gateway differs, replace `172.19.112.1` with your address. Paste the QEMU command as one line:

```cmd
cd /d "%USERPROFILE%\wuftpd-lab"
"C:\Program Files\qemu\qemu-system-i386.exe" -machine pc -accel tcg -cpu pentium -m 128 -drive file=redhat62.qcow2,format=qcow2,if=ide -netdev user,id=net0,hostfwd=tcp:172.19.112.1:2121-:21 -device ne2k_pci,netdev=net0
```

| Network option | What it does |
|---|---|
| `-netdev user,id=net0` | Creates QEMU's private network and names it `net0`. |
| `hostfwd=tcp:172.19.112.1:2121-:21` | Forwards connections received on Windows at `172.19.112.1`, TCP port `2121`, to the guest's FTP port `21`. |
| `-device ne2k_pci,netdev=net0` | Connects an emulated PCI network card to `net0`. Red Hat recognized it as **Realtek RTL-8029(AS)**. |

**3. Configure the adapter in Red Hat.** When Red Hat detects the Realtek card, choose **Configure**, answer **Yes** to setting up networking, and select **dynamic IP configuration (BOOTP/DHCP)**. Enable activation at boot if prompted.

Log in to **Red Hat** as root and check the address:

```sh
/sbin/ifconfig eth0
```

Our VM reported `inet addr:10.0.2.15`. If you see only `127.0.0.1`, that is the guest's loopback address. List all interfaces with:

```sh
/sbin/ifconfig -a
```

If `eth0` is missing, check that you used the networked startup command with `ne2k_pci`. The offline command disables the adapter.

**4. Check FTP from WSL Ubuntu.** With Red Hat running, open the **Ubuntu terminal** and use your Windows gateway and forwarded port:

```sh
nc -v 172.19.112.1 2121
```

Look for a line beginning with `220` and containing the WU-FTPD server name or version. That greeting is the evidence to capture for a WSL-to-guest FTP connection. Type `QUIT` and press **Enter** to disconnect. The team recorded the guest address and a local FTP login. A greeting captured in WSL is still pending.

## Fix a repeating `hda: lost interrupt` message

Use this section if the message repeats during disk detection. On our VM, we tested a boot option once before saving it.

1. Hold **Shift** as LILO starts. At the `boot:` prompt, type `linux noapic` and press **Enter**.
2. If Red Hat reaches login, log in as `root`. Back up the boot configuration once:

   ```sh
   cp -p /etc/lilo.conf /etc/lilo.conf.bak
   ```

3. Open the file at the first line:

   ```sh
   vi +1 /etc/lilo.conf
   ```

4. Press **Shift+O** (capital letter O). This opens a new line above the current line and puts `vi` in insert mode. Type exactly:

   ```text
   append="noapic"
   ```

5. Press **Esc**, type `:wq`, and press **Enter**.
6. Check the saved line and apply the configuration:

   ```sh
   head -5 /etc/lilo.conf
   /sbin/lilo
   ```

7. Our `/sbin/lilo` output included `Added linux *` and `Added linux-up`. If yours reports an error, resolve it before rebooting. After a successful update, run `reboot` and let the default entry start.

## Verify the installation

In the **Red Hat console**, run:

```sh
cat /etc/redhat-release
rpm -q wu-ftpd
rpm -q anonftp
```

| Check | What our VM reported |
|---|---|
| Operating system | Red Hat Linux release 6.2 (Zoot) |
| FTP server package | `wu-ftpd-2.6.0-3` |
| Anonymous FTP support | `anonftp-3.0-3` |
| FTP login to `127.0.0.1` inside Red Hat | `230 Guest login ok, access restrictions apply.` |
| Address assigned to Red Hat's `eth0` | `10.0.2.15` |

## Shut down and back up the VM

In **Red Hat**, if you are logged in as an ordinary user, run `su -` and enter the VM's root password. Then run:

```sh
shutdown -h now
```

Wait for the halt message and close QEMU. In **Windows Command Prompt**, save a backup of the powered-off disk:

```cmd
cd /d "%USERPROFILE%\wuftpd-lab"
if not exist redhat62-clean.qcow2 copy /b redhat62.qcow2 redhat62-clean.qcow2
```

This keeps the first backup if one already exists. Keep the ISO, virtual disks, and passwords outside the Git repository.

[QEMU command-line reference](https://www.qemu.org/docs/master/system/invocation.html)