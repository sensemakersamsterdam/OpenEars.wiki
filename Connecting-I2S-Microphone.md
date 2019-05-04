# UNDER CONSTRUCTION
## I2S Microphone on Raspberry
**Warning:** Some steps are model dependent. This is marked in the steps below. And I tried on a Pi ZeroW. So if someone has tried the B+ with good result, please change this warning.

Best to use an ssh terminal (putty from Windows or ssh from your Linux box) for the changes.\
The steps are:

1. Preferrably update the Pi with:\
`sudo apt update`\
`sudo apt upgrade`\
Accept the defaults when questions are asked.
1. Enable I2S in **/boot/config.txt**. Sudo-edit the file and uncomment the line `#dtparam=i2s=on` to `dtparam=i2s=on`
1. To load the I2S modules sudo-edit **/etc/modules** and a line containing `snd-bcm2835` at the end.
1. Then (probably optionally) update the RasPi firmware with:
    1. `sudo apt-get update` (if not already done before)
    1. `sudo apt-get install rpi-update`
    1. `sudo rpi-update` and accept all questions. 
1. Time to reboot with `sudo shutdown -r now`
1. Then verify if the modules were loaded with: `lsmod | grep i2s.` It should give you something like:
> snd_soc_bcm2835_i2s 8010  0\
regmap_mmio             4683  1 snd_soc_bcm2835_i2s\
snd_soc_core          179503  1 snd_soc_bcm2835_i2s\
snd_pcm                92916  4 snd_pcm_dmaengine,snd_soc_bcm2835_i2s,snd_bcm2835,snd_soc_core

