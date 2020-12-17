# Remote Access (SSH)
If you would like to access the Pi4 remotely via SSH you can follow [the official guide](https://www.raspberrypi.org/documentation/remote-access/ssh/unix.md) to do so.

1. Get the IP of the PI (on Pi/host)
```bash
hostname -I
```

2. SSH from your computer
```bash
ssh -Y pi@<IP of Pi>
```
please note that the `-Y` flag makes graphical interfaces of openCV to be forwarded to your client.

3. Provide the password for the Pi and proceed

4. When finished working with the Pi, turn it off with
```bash
sudo shutdown -h now
```
wait until the LED stops blinking + 5 secs, then turn off the power supply as well. 

## Preferred workflow with remote access
the automatic test suite will accomplish unit tests. To further see the real behaviour of the code on a Pi environment, you will need to use the following workflow.

1. _(Pi)_ Turn on Pi
2. _(Pi)_ SSH into Pi
3. _(Pi)_ `cd` to repo
4. _(Pi)_ use `git pull` and other git commands to sync your repo on the Pi
5. _(Pi)_ test functionality of interest
6. **_(PC)_** change functionality from advanced editor like PyCharm (not on Pi)
7. **_(PC)_** use `git push` to sync your new changes
8. _(Pi)_ continue from step `4.`