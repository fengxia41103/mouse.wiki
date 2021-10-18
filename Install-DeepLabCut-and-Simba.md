# Prerequisite

- `docker` and `docker-compose`. Refer to [docker official guide](https://docs.docker.com/get-docker/) for details.
- [`git`](https://git-scm.com/downloads)

You should be comfortable w/ basic git commands and docker commands such as `git clone` and `docker-compose up`. These operations are also available through the application GUI menu for Windows equivalent. How to use them is outside the scope of this doc.

Below we will use command line for illustration purpose.

# Installation

## Linux host

1. Clone this repo.
2. Enable X server display: `xhost +`.
3. In the repo's root folder, run `docker-compose up`.

## Windows host

1. Clone this repo.
2. Install [VcXsrv](https://sourceforge.net/projects/vcxsrv/)
3. Run XLaunch from start menu, or if not found, try looking for xlaunch.exe at the default install location “C:\Program Files\VcXsrv\xlaunch.exe”.
4. Go with all the default settings, however **MUST** check “Disable access control”.
    ![](https://miro.medium.com/max/1094/1*ihco-ShEHQtbwHBGmtIOZg.png)
5. Verify X server icon is in the system tray
    ![](https://miro.medium.com/max/1094/1*VoXIat-NRS1M4hov0UHRwQ.png)
6. Open a CMD terminal window, use `ipconfig` to find your computer's IP
7. Edit `docker-compose`, line says `DISPLAY:`, **change it to** `$DISPLAY: "192.168.0.16:1"`, assuming your P is `192.168.0.16`. Change accordingly.
8. In the repo's root folder, run `docker-compose up`.

## Choose DeepLabCut or Simba, not both

If you want to run either, replace the `docker-compose up` above w/:

- for DeepLabCut: `docker-compose up deep`
- for simba: `docker-compose up simba`

Once the docker has finished, you should see the application GUI.