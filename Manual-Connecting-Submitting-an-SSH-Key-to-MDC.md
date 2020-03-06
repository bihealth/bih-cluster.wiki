# Submitting an SSH Key to MDC

For MDC users, SSH keys are submitted through the MDC PersDB interface (see below).
PersDB is not maintained by BIH HPC IT but by MDC IT.

:warning:
The SSH keys are only activated over night.
This is out of our control.
Contact helpdesk@mdc-berlin.de for more information.
:warning:

## Detour: Using MDC VMWare View to get into MDC Intranet

In case you are not within the MDC network, connect to MDC VMWare view first and use the web brower in the Window session.

- Go to the [MDC VMWare View](https://view.mdc-berlin.de)
- Click "VMWare Web Viewer"
- Login with MDC username and password.
- Select Windows 7.
- Open Firefox or Internet Browser

## Enter MDC PersDB

- If you are inside MDC network, you can start here, OR
- If you have the MDC VMWare Web Viewer open, start here.

### Log into MDC PersDB

- Open https://persdb.mdc-berlin.net/login
- Login with MDC username and password again

<img src="figures/01_Login.png" width="500px" align="center" />

### Click on "Mein Profil"

<img src="figures/02_After_Login.png" width="500px" align="center" />

### Click on "Zusaetzliches (ssh public key) -> Bearbeiten"

- This is the middle item.

<img src="figures/03_Select_Keys.png" width="500px" align="center" />

### Click "Neue zusaetzliche Eigenschaft anlegen"

- Most probably, you don't have any entries yet.

<img src="figures/04_Add_Keys.png" width="500px" align="center" />

### Activate the VMWare View Menu

- This is the only way to get your SSH key into the clipboard of the Windows instance that has MDC PersDB open. :rolleyes:

<img src="figures/05_Expand_Menu.png" width="500px" align="center" />

### Activate Clipboard Window

1. Click (middle) clipboard button.
2. The clipboard window appears.
3. Close the VMWare View window again.

<img src="figures/06_Show_Clipboard.png" width="500px" align="center" />

### Register SSH key

1. Paste SSH key from `~/.ssh/id_rsa.pub` into the clipboard window. Ensure that the whole file contents is there (should end with your email address)
2. Left-click the "Inhalt" text box to put the cursor there
3. Right-click the "Inhalt" text box, make the context menu appear, and click "Einfuegen"
4. Click Submit

<img src="figures/07_Paste_from_Clipboard.png" width="500px" align="center" />

### Notify us

Please send a message to [hpc-gatekeeper@bihealth.de](mailto:hpc-gatekeeper@bihealth.de) that you uploaded an SSH key, or that you had one before.

### You're Done

  Thus, you will only be able to connect the next day.
- Bask in the glory of having completed this process.

## Going On

- :arrow_right: [Connecting via SSH](Manual-Connecting-Connecting-via-SSH)
- :arrow_left: [Generating an SSH Key](Manual-Connecting-Generating-an-SSH-Key)
- :arrow_up: [Table of Contents](home)
