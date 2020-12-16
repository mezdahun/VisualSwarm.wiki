# Remote Access (SSH)
If you would like to access the Pi4 remotely via SSH you can follow [the official guide](https://www.raspberrypi.org/documentation/remote-access/ssh/unix.md) to do so.

1. Get the IP of the PI (on Pi/host)
```bash
hostname -I
```

2. SSH from your computer
```bash
ssh pi@<IP of Pi>
```

3. Provide the password for the Pi and proceed

## Prefreed workflow with remote access
1. Turn on Pi
2. SSH into Pi
3. `cd` to repo
4. use `git pull` and other git commands to sync your repo on the Pi
5. test funcctionality of interest
6. change functionality from advanced editor like PyCharm (not on Pi)
7. use `git push` to sync your new changes
8. continue from step `4.`