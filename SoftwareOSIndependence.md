**Problem**

- WPF: The user interface (desktop-user-interface-library from WindowsOS)
- WinForms / Microsoft.Win32 / Windows‑APIs: OpenFileDialog, MessageBox, Microsoft.Win32, etc.

**Needed for OS independence**

- Removal/Adaption of all Windows‑specific calls (Microsoft.Win32, WPF‑APIs, hardcoded DLL‑names / Path-seperator-signs).

**Possability atm**

- WINE (https://www.winehq.org/) for Linux/MacOS 
  - (no documentation about it for BS3 yet, your help writing the article is welcome)

**Proposition**

- OS independent UI

- Docker Desktop (as docker is best with a Linux environment, WINE then could put into the docker BS3 image)
  - // A growing UKS would need settings to be done in Docker. Thats a possable complication point.
    - A Docker Volume ist just a folder on the mashine, and only restricted by the partition size. No need to configure a docker volume size.
