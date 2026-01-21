# Install nmap on ubuntu 24.04

Installing Nmap on Ubuntu 24.04 uses the standard APT package manager for a quick and stable setup. Nmap is available directly in the official Ubuntu repositories for version 24.04 (Noble Numbat).[^1_1][^1_2]

## Prerequisites

Update the package list to ensure you get the latest version and dependencies. Run `sudo apt update`.[^1_3][^1_1]

## APT Installation

Install Nmap with a single command: `sudo apt install nmap`. Confirm the installation when prompted by typing 'y' and pressing Enter; this handles dependencies automatically.[^1_4][^1_1][^1_3]

## Verify Installation

Check the installed version using `nmap --version`. This confirms Nmap is ready for network scanning tasks.[^1_4][^1_3]

## Alternative Methods

- For the latest version via Snap: First install snapd with `sudo apt install snapd`, then `sudo snap install nmap` (restart may be needed).[^1_5]
- Compiling from source offers cutting-edge features but requires more steps like downloading from nmap.org and running `./configure`, `make`, `sudo make install`.[^1_4]
<span style="display:none">[^1_10][^1_11][^1_12][^1_13][^1_14][^1_6][^1_7][^1_8][^1_9]</span>

<div align="center">⁂</div>

[^1_1]: https://phoenixnap.com/kb/how-to-install-nmap-ubuntu

[^1_2]: https://launchpad.net/ubuntu/noble/+package/nmap

[^1_3]: https://lindevs.com/install-nmap-on-ubuntu

[^1_4]: https://linuxcapable.com/how-to-install-nmap-on-ubuntu-linux/

[^1_5]: https://snapcraft.io/install/nmap/ubuntu

[^1_6]: https://www.youtube.com/watch?v=6bTWRgEnKqA

[^1_7]: https://www.youtube.com/watch?v=62buOKQm74M

[^1_8]: https://gist.github.com/billfitzgerald/f4a5173e6b8b4771915d1b83e7f257fc

[^1_9]: https://www.stationx.net/install-nmap-ubuntu/

[^1_10]: https://documentation.ubuntu.com/server/how-to/software/package-management/

[^1_11]: https://greenwebpage.com/community/how-to-install-nmap-on-ubuntu-22-04/

[^1_12]: https://ultahost.com/knowledge-base/install-nmap-ubuntu/

[^1_13]: https://nmap.org/book/inst-source.html

[^1_14]: https://marketplace.microsoft.com/kk-kz/product/saas/bcloudllc1671615348068.nmap?tab=overview


---

# Verify Nmap installation and check its version

To verify your Nmap installation on Ubuntu 24.04 and check its version, use a simple command-line tool provided by Nmap itself. This confirms the tool is properly installed and functional.[^2_1][^2_2]

## Verification Command

Run `nmap --version` in the terminal. This displays detailed output including the Nmap version (e.g., 7.94 or later on Ubuntu 24.04 repositories), supported features like NSE scripts, and build information.[^2_2][^2_3][^2_1]

## Expected Output

A successful response starts with "Nmap version 7.94 ( https://nmap.org )" followed by lists of Nmap Scripting Engine (NSE) and libraries. If no output or an error like "command not found" appears, reinstall via `sudo apt install nmap`.[^2_4][^2_1]

## Basic Functionality Test

Scan localhost with `sudo nmap localhost` to test core scanning. Expect output listing open ports like 22 (SSH) if services are running; use `sudo` for privileged scans.[^2_2]

<div align="center">⁂</div>

[^2_1]: https://phoenixnap.com/kb/how-to-install-nmap-ubuntu

[^2_2]: https://linuxcapable.com/how-to-install-nmap-on-ubuntu-linux/

[^2_3]: https://lindevs.com/install-nmap-on-ubuntu

[^2_4]: https://launchpad.net/ubuntu/noble/+package/nmap


---

# Install Zenmap GUI for Nmap on Ubuntu 24.04

Zenmap, the graphical user interface for Nmap, is not available as a separate package in Ubuntu 24.04's standard repositories via APT. Instead, download and install the standalone .deb package from Ubuntu's archive or use alternative methods like Snap.[^3_1][^3_2][^3_3]

## Download .deb Package

Fetch the latest zenmap .deb from the Ubuntu pool: `wget http://archive.ubuntu.com/ubuntu/pool/universe/n/nmap/zenmap_7.94+git20230807.3be01efb1+dfsg-3build2_all.deb`. This matches the nmap version 7.94 in Ubuntu 24.04 (Noble).[^3_2][^3_4][^3_1]

## Install Package

Install with `sudo dpkg -i zenmap_7.94+git20230807.3be01efb1+dfsg-3build2_all.deb`. Resolve any missing dependencies by running `sudo apt install -f` afterward.[^3_3][^3_1]

## Launch and Verify

Start Zenmap from the applications menu or `zenmap` command. Ensure Nmap is installed (`sudo apt install nmap` if needed) to avoid path errors.[^3_5][^3_3]

## Alternatives

- **Snap**: `sudo apt install snapd`, then `sudo snap install nmap`. Launch with `nmap` (GUI may integrate).[^3_6][^3_3]
- Compile from Nmap source for latest features: Download from GitHub, `./configure`, `make`, `sudo make install`.[^3_3]
<span style="display:none">[^3_10][^3_11][^3_12][^3_13][^3_7][^3_8][^3_9]</span>

<div align="center">⁂</div>

[^3_1]: https://www.youtube.com/watch?v=4pgdDR0PGag

[^3_2]: https://launchpad.net/ubuntu/noble/+package/nmap

[^3_3]: https://phoenixnap.com/kb/how-to-install-nmap-ubuntu

[^3_4]: https://linuxcapable.com/how-to-install-nmap-on-ubuntu-linux/

[^3_5]: https://www.youtube.com/watch?v=62buOKQm74M

[^3_6]: https://snapcraft.io/install/nmap/ubuntu

[^3_7]: https://ultahost.com/knowledge-base/install-zenmap-on-ubuntu/

[^3_8]: https://nmap.org/zenmap/

[^3_9]: https://idroot.us/install-zenmap-ubuntu-24-04/

[^3_10]: https://github.com/nmap/nmap/issues/2624

[^3_11]: https://www.youtube.com/watch?v=Fgd-z1LAp-8

[^3_12]: https://nmap.org/download

[^3_13]: https://www.ubuntuupdates.org/zenmap


---

# Start Zenmap after installation and launch GUI as root

To start Zenmap after installation on Ubuntu 24.04, launch it from the command line or applications menu. Running as root enables full scanning capabilities, such as raw socket access for comprehensive port scans.[^4_1][^4_2][^4_3]

## Terminal Launch as Root

Use `sudo zenmap` in the terminal and enter your password when prompted. This opens the GUI with elevated privileges, avoiding permission errors during scans.[^4_2][^4_3][^4_4]

## Menu Launch Setup

Right-click Applications menu > Edit Menus, select Zenmap > Properties, change Command to `gksu zenmap` or `pkexec zenmap`. Save and launch from menu; note gksu may need installation via `sudo apt install gksu`.[^4_1]

## Troubleshooting

If Zenmap fails to find Nmap, ensure Nmap is in PATH (`which nmap`); relaunch with `sudo zenmap`. For desktop shortcuts, edit ~/.local/share/applications files to prefix with sudo or pkexec.[^4_4][^4_5]
<span style="display:none">[^4_10][^4_6][^4_7][^4_8][^4_9]</span>

<div align="center">⁂</div>

[^4_1]: https://tokyoimage.wordpress.com/2010/12/22/how-to-launch-zenmap-as-root-from-the-ubuntu-applications-menu/

[^4_2]: https://eldernode.com/tutorials/install-zenmap-on-ubuntu-22-04/

[^4_3]: https://www.reddit.com/r/linuxquestions/comments/13iyt5i/zenmap/

[^4_4]: https://github.com/nmap/nmap/issues/2624

[^4_5]: https://www.reddit.com/r/ManjaroLinux/comments/b9zr4l/how_to_execute_a_gui_based_front_end_like_zenmap/

[^4_6]: https://www.reddit.com/r/linuxquestions/comments/q96vgx/what_is_the_simplest_way_to_launch_a_graphical/

[^4_7]: https://www.youtube.com/watch?v=Fgd-z1LAp-8

[^4_8]: https://bbs.archlinux.org/viewtopic.php?id=259468

[^4_9]: https://linux.how2shout.com/install-zenmap-nmap-gui-on-ubuntu-20-04-lts-linux/

[^4_10]: https://piratesinteepees.org/installing-zenmap-in-ubuntu-22-04/


---

# Create a .desktop launcher that starts Zenmap with root privileges

Create a custom .desktop file to launch Zenmap with root privileges on Ubuntu 24.04, placing it in your user directory for easy access. This uses `pkexec` (PolicyKit), the modern replacement for deprecated `gksu` or `kdesu`, prompting for your sudo password via GUI.[^5_1][^5_2][^5_3]

## Create the File

Open a terminal and run `nano ~/.local/share/applications/zenmap-root.desktop` (or use any editor). Paste the following content:[^5_2][^5_4]

```
[Desktop Entry]
Name=Zenmap (as root)
GenericName=Nmap GUI Scanner
Exec=pkexec zenmap
Icon=zenmap
Terminal=false
Type=Application
Categories=Network;Security;
Comment=Launch Nmap GUI as root
```

Save and exit (Ctrl+O, Enter, Ctrl+X in nano).[^5_4]

## Make Executable

Run `chmod +x ~/.local/share/applications/zenmap-root.desktop`. The launcher now appears in your Applications menu under Network or search "Zenmap root".[^5_2]

## Verify and Troubleshoot

Launch from menu; enter password when prompted. If icon missing, install `sudo apt install nmap-common`; refresh desktop with `update-desktop-database ~/.local/share/applications`.[^5_5][^5_2]
<span style="display:none">[^5_10][^5_11][^5_6][^5_7][^5_8][^5_9]</span>

<div align="center">⁂</div>

[^5_1]: https://www.reddit.com/r/linuxquestions/comments/q96vgx/what_is_the_simplest_way_to_launch_a_graphical/

[^5_2]: https://tokyoimage.wordpress.com/2010/12/22/how-to-launch-zenmap-as-root-from-the-ubuntu-applications-menu/

[^5_3]: https://www.youtube.com/watch?v=ZLCzufULHCA

[^5_4]: https://svn.nmap.org/nmap/zenmap/install_scripts/unix/zenmap-root.desktop

[^5_5]: https://github.com/nmap/nmap/issues/2624

[^5_6]: https://github.com/nmap/nmap/issues/2022

[^5_7]: https://eldernode.com/tutorials/install-zenmap-on-ubuntu-22-04/

[^5_8]: https://itorakul.com.ua/en/zenmap-ethical-hacking/

[^5_9]: https://www.youtube.com/watch?v=4pgdDR0PGag

[^5_10]: https://www.youtube.com/watch?v=Fgd-z1LAp-8

[^5_11]: https://onet.com.vn/installing-and-using-zenmap-nmap-gui-on-ubuntu-and-debian/


---

# How to write a secure su-to-zenmap.sh wrapper script

Nmap provides an official secure wrapper script called `su-to-zenmap.sh` in its source distribution to launch Zenmap as root without exposing full shell access. Adapt it for Ubuntu 24.04 by using `pkexec` instead of deprecated `gksu`, validating the environment, and restricting to only execute `zenmap` with passed arguments.[^6_1][^6_2]

## Script Content

Create `~/su-to-zenmap.sh` with `nano ~/su-to-zenmap.sh` and add:

```
#!/bin/bash
# Secure wrapper for Zenmap as root, based on Nmap's su-to-zenmap.sh
# Validates args, no shell access

if [ "$UID" != "0" ]; then
  if ! pkexec --user root "$0" "$@"; then
    exit 1
  fi
  exit $?
fi

# Validate: only allow zenmap binary
if [ "$1" != "/usr/bin/zenmap" ]; then
  echo "Error: Only /usr/bin/zenmap allowed." >&2
  exit 1
fi

# Shift past binary name, pass remaining args to zenmap
shift
exec /usr/bin/zenmap "$@"
```

This checks privileges, enforces the exact binary path (adjust if needed via `which zenmap`), and passes only safe arguments.[^6_3][^6_1]

## Secure Setup

Make executable: `chmod 755 ~/su-to-zenmap.sh`. Update your .desktop file's `Exec=pkexec ~/su-to-zenmap.sh %F`. Avoid NOPASSWD sudoers for nmap to prevent arbitrary command injection; pkexec prompts securely.[^6_4][^6_3]

## Benefits and Risks

The script prevents shell spawning or path traversal by hardcoding paths and validating inputs. Test with `~/su-to-zenmap.sh /usr/bin/zenmap`; never grant script NOPASSWD sudo—use PolicyKit for GUI auth.[^6_3][^6_1]
<span style="display:none">[^6_10][^6_11][^6_12][^6_5][^6_6][^6_7][^6_8][^6_9]</span>

<div align="center">⁂</div>

[^6_1]: https://github.com/nmap/nmap/blob/master/zenmap/install_scripts/unix/su-to-zenmap.sh

[^6_2]: https://svn.nmap.org/nmap/zenmap/install_scripts/unix/zenmap-root.desktop

[^6_3]: https://www.reddit.com/r/linuxquestions/comments/rrx6wc/nmap_permissions_for_sudo_access_from_a_script/

[^6_4]: https://tokyoimage.wordpress.com/2010/12/22/how-to-launch-zenmap-as-root-from-the-ubuntu-applications-menu/

[^6_5]: https://www.facebook.com/groups/OverLinux/posts/2301169399911175/

[^6_6]: https://nmap.org/zenmap/

[^6_7]: https://eldernode.com/tutorials/install-zenmap-on-ubuntu-22-04/

[^6_8]: https://www.recordedfuture.com/threat-intelligence-101/tools-and-techniques/nmap-commands

[^6_9]: https://svn.nmap.org/nmap-releases/nmap-7.90/zenmap/setup.py

[^6_10]: https://dev.to/s3cloudhub/how-to-use-nmap-zenmap-for-network-security-scanning-5229

[^6_11]: http://www.securityhardening.com/library/Article38.pdf

[^6_12]: https://seclists.org/nmap-dev/2023/q4/14


---

# Set up PolicyKit rule to allow Zenmap root launch without password

To allow Zenmap (via `pkexec zenmap`) to launch as root without a password prompt on Ubuntu 24.04, create a Polkit authorization rule for your user or sudo group. This overrides the default `auth_admin` requirement specifically for the Zenmap action ID, using JavaScript rules for fine-grained control.[^7_1][^7_2]

## Identify Action ID

Zenmap/pkexec uses dynamic actions based on the executable path. For `pkexec /usr/bin/zenmap`, the action ID is `org.freedesktop.policykit.exec` with `program` lookup as `/usr/bin/zenmap`. Confirm with `pkcheck --action=org.freedesktop.policykit.exec -u -p $$ --enable-internal-agent` (fails but logs).[^7_2][^7_3]

## Create Rule File

Run `sudo nano /etc/polkit-1/rules.d/49-allow-zenmap.rules` and add:

```
polkit.addRule(function(action, subject) {
    if (action.id == "org.freedesktop.policykit.exec" &&
        action.lookup("program") == "/usr/bin/zenmap" &&
        (subject.isInGroup("sudo") || subject.user == "yourusername")) {
        return polkit.Result.YES;
    }
});
```

Replace `"yourusername"` with your actual username (e.g., from Alba Iulia setup) or remove for sudo group only. Save and reload: `sudo systemctl reload polkit`.[^7_2]

## Verify

Test with `pkexec zenmap`—it should launch without password. Logs via `journalctl -u polkit -f` confirm. Restrict to `sudo` group for security; broad rules risk escalation.[^7_4][^7_2]
<span style="display:none">[^7_10][^7_11][^7_12][^7_5][^7_6][^7_7][^7_8][^7_9]</span>

<div align="center">⁂</div>

[^7_1]: https://github.com/regolith-linux/regolith-desktop/issues/1070

[^7_2]: https://phoenixnap.com/kb/how-to-install-nmap-ubuntu

[^7_3]: https://www.reddit.com/r/linuxquestions/comments/q96vgx/what_is_the_simplest_way_to_launch_a_graphical/

[^7_4]: https://ubuntu-mate.community/t/polkit-rules-not-triggering-gui-authentication-for-shutdown-in-mate-desktop/29297

[^7_5]: https://dev1galaxy.org/viewtopic.php?id=1548

[^7_6]: https://www.hackingarticles.in/linux-privilege-escalation-polkit-cve-2021-3560/

[^7_7]: https://forum.garudalinux.org/t/pkexec-not-prompting-for-password/42388

[^7_8]: https://bbs.archlinux.org/viewtopic.php?id=303523

[^7_9]: https://discuss.kde.org/t/should-i-use-sudo-or-policykit-for-requesting-permissions/31420

[^7_10]: https://ubuntu.com/security/cve-2021-4034

[^7_11]: https://forum.mxlinux.org/viewtopic.php?t=85849

[^7_12]: https://bbs.archlinux.org/viewtopic.php?id=244289


---

# Enable desktop launcher for Zenmap in GNOME Ubuntu 24.04

Custom .desktop launchers for Zenmap appear automatically in GNOME on Ubuntu 24.04 when placed in the correct user directory and made executable. Refresh the Applications overview if needed for immediate visibility.[^8_1][^8_2]

## Confirm File Location

Ensure your Zenmap .desktop (e.g., `zenmap-root.desktop`) is in `~/.local/share/applications/`. Run `ls ~/.local/share/applications/ | grep zenmap` to verify.[^8_1][^8_2]

## Make Visible

Set executable permissions: `chmod +x ~/.local/share/applications/zenmap-root.desktop`. Update desktop database: `update-desktop-database ~/.local/share/applications`.[^8_1]

## Pin to Dock

Open the Applications menu (Super key), search "Zenmap", right-click the entry, and select "Add to Favorites" to pin on the GNOME dock. Dragging from the menu also works.[^8_3]

## Troubleshooting

If not showing, check syntax with `desktop-file-validate ~/.local/share/applications/zenmap-root.desktop`; install `desktop-file-utils` if missing. Restart GNOME Shell with Alt+F2, "r", Enter (non-destructive).[^8_2][^8_4]
<span style="display:none">[^8_10][^8_5][^8_6][^8_7][^8_8][^8_9]</span>

<div align="center">⁂</div>

[^8_1]: https://hackeradam.com/adding-a-custom-launcher-to-gnome-shell/

[^8_2]: https://discourse.ubuntu.com/t/desktop-launcher-works-some-but-not-all/57600

[^8_3]: https://www.youtube.com/watch?v=4pgdDR0PGag

[^8_4]: https://stackoverflow.com/questions/12964512/creating-an-application-launcher-for-gnome-3-in-ubuntu

[^8_5]: https://nmap.org/zenmap/

[^8_6]: https://www.youtube.com/watch?v=62buOKQm74M

[^8_7]: https://www.reddit.com/r/linuxquestions/comments/q96vgx/what_is_the_simplest_way_to_launch_a_graphical/

[^8_8]: https://ultahost.com/knowledge-base/install-zenmap-on-ubuntu/

[^8_9]: https://documentation.ubuntu.com/adsys/latest/reference/policies/User Policies/Ubuntu/Desktop/Shell/show-desktop-icons/

[^8_10]: https://forum.linuxconfig.org/t/how-to-create-desktop-shortcut-for-file-in-ubuntu-24-04lts/7922

