## Insert a Wi-Fi dongle

  Sadly, the *only* wi-fi dongle that works with the native EV3 firmware is the bulky
[NETGEAR N150 Wi-Fi USB Adapter (WNA1100)](http://www.amazon.com/NETGEAR-N150-Wi-Fi-Adapter-WNA1100/dp/B0036R9XRU).
The [ev3dev](http://www.ev3dev.org) distro supports the NETGEAR N150, but it also works with smaller dongles, e.g.,
the [Edimax EW-7811Un](http://www.amazon.com/Edimax-EW-7811Un-150Mbps-Raspberry-Supports/dp/B003MTTJOY).
Thus, if you are content using Bluetooth for connectivity in the native mode and Wi-Fi in the 
[ev3dev](http://www.ev3dev.org)
mode, then get the smaller dongle. If you want Wi-Fi support in both modes, then you should get the NETGEAR N150.

Please note: the [NETGEAR G54/N150] (http://www.amazon.com/dp/B004VDR37K/ref=twister_B00F4PTSKY) 
does not work with either mode.

Insert a Wi-Fi dongle in the EV3. Navigate to **Wireless and Networks** in Brickman and then click on **Wi-Fi**.
You will be able to determine at this point if the Wi-Fi dongle is supported by ev3dev. If it is, you will see the option
select **Powered** and then **Start Scan**.  You should choose an SID and enter your password. 

## Verify hostname is found with the *ping* command

Once booted and connected to the network, the EV3 should be reachable as **ev3dev** from your Mac. 
To verify this, open a Terminal window and type:

```bash
$ ping ev3dev
PING ev3dev (192.168.1.230): 56 data bytes
64 bytes from 192.168.1.230: icmp_seq=0 ttl=64 time=556.833 ms
64 bytes from 192.168.1.230: icmp_seq=1 ttl=64 time=12.056 ms
64 bytes from 192.168.1.230: icmp_seq=2 ttl=64 time=12.828 ms
64 bytes from 192.168.1.230: icmp_seq=3 ttl=64 time=8.587 ms
```

You can terminate the ping command with Control-C.

The output indicates that your Mac sees the host **ev3dev** at IP 192.168.1.230.
It is okay if you get a different IP address. 

If you see this output:

```bash
$ ping ev3dev
ping: cannot resolve ev3dev: Unknown host
```

try rebooting your Mac and/or your EV3.

## Login to the EV3 with the *ssh* command

Now log into **ev3dev** as the user **robot** (using the password **maker**) with ssh:

```bash
$ ssh robot@ev3dev
```

## Update the ev3dev software

Download and install the latest and greatest distro bits with:

```bash
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get dist-upgrade

$ # Reboot the EV3
$ sudo /sbin/shutdown --reboot now
```

