## I2S Microphone on Raspberry
**Warning: ** Initial set-up on RasPi ZeroW.  May be different on other models.

Steps:
* Use ssh terminal for the changes.
* Preferrably update the Pi with:\
`sudo apt update`\
`sudo apt upgrade`\
Accept the defaults when questions are asked.
* Enable I2S in **/boot/config.txt**. Sudo--edit the file and uncomment the line `#dtparam=i2s=on` to `dtparam=i2s=on`
* Load the I2S modules. Sudo-edit **/etc/modules** and a line containing `snd-bcm2835` at the end. 