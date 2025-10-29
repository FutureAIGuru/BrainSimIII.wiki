**Problem**

- The user interface uses 'WPF'/'WinForms' (desktop-user-interface-library from WindowsOS)

**Possability atm**

- WINE (https://www.winehq.org/) for Linux/MacOS 
  - (no documentation about it for BS3 yet, your help writing the article is welcome)

**Proposition**

- Docker Desktop (as docker is best with a Linux environment, WINE then could put into the docker BS3 image)
  - // A growing UKS would need settings to be done in Docker. Thats a possable complication point.
    - A Docker Volume ist just a folder on the mashine, and only restricted by the partition size. No need to configure a docker volume size.
