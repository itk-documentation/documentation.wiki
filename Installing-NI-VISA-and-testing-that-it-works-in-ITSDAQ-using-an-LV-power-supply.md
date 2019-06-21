This page is currently unfinished.

The following instructions are based on those at:
* http://www.ni.com/product-documentation/54754/en/
* https://twiki.cern.ch/twiki/bin/viewauth/Atlas/ITSDAQHvLvInterlock

Tested on CentOS 7 with kernel version 3.10.0-957.21.2.el7.x86_64, ROOT version 6.16/00 and Python 2.7.16.

## Installation of NI drivers

1. From the Supporting Files [the driver download page](http://www.ni.com/download/ni-linux-device-drivers-2018/7664/en/), download the following. (The main file `NI Linux Device Drivers.zip` contains the RPM packages for all distributions.)
  * the repository addon, called `rpm_DISTRIBUTION.rpm`, where DISTRIBUTION corresponds to your distribution (e.g. rpm_RHEL7CentOS7.rpm).
  * `DriverUpdates.zip`

2. Install the NI repository addon:
    sudo rpm -i rpm_RHEL7CentOS7.rpm

3. To access more recent device drivers, NI says that a repository update must be installed. To do this, extract `DriverUpdates.zip` and select the file appropriate to your distribution (e.g. `ni-pxiplatformservices-18.1.0_RHEL7CentOS7.rpm`). Install this as in step 2.

4. Install NI-VISA packages. (Some of these may not be necessary?):  
`sudo yum install nivisa nivisa-devel nivisa-config ni-488.2 ni-daqmx ni-visa-interactive-control`

5. Ensure that the kernel is up-to-date (May not be necessary):
`sudo yum update`

6. Reboot the machine.

7. Run `sudo dkms autoinstall`. (TODO: this step fails with the error `niswdk/18.1.1f1 autoinstall failed due to missing dependencies: nicdrk niscdk`, but this doesn't seem to matter.)

## Setting up permissions

8. udev rules are needed to make the virtual serial ports accessible to non-root users. Place the following in a new file, `/etc/udev/rules.d/99-nivisa.rules`.
```
KERNEL=="ttyACM0", SUBSYSTEM=="tty", MODE="0666"
KERNEL=="ttyACM1", SUBSYSTEM=="tty", MODE="0666"
```
9. To access serial ports it is also probably necessary to add the user to the `dialout` group:
`sudo usermod -aG dialout your_username`

10. At this point a reboot may be required to apply the rules. (Just reloading the rules with `sudo udevadm control --reload-rules && udevadm trigger` was not confirmed to work but may.)

## Compiling ITSDAQ

11. Ensure that ROOT is in the PATH.

12. Enter the `itsdaq-sw` directory.

13. It is now necessary to find out which port the LV supply is connected at. This can be done by running `NIvisaic` (GUI) or `lsni -a` (CLI) with the power supply on and off; the power supply is the entry which disappears when it is turned off. On our system this was `ASRL5::INSTR`.

When the power supply is turned off and on again, it disappears but does not reappear in the NI device list (likewise, `/dev/ttyACM0` disappears and isn't recreated). Unplugging it from the computer and reinserting the cable, possibly also restarting the supply again, may fix this.

14. The name of the LV supply's port is currently hardcoded in the file `macros/LoadSupplies.cpp`. Under `case 4`, make sure `char psName[20] = "ASRL5::INSTR" is set as appropriate.

15. In `macros/Stavelet.cpp`, `Int_t lvtype` must be set to 4.

16. Now recompile ITSDAQ with VISA support:
```
python waf clean
python waf configure --enable-visa --with-boost=/usr/lib64/  --enable-tests --enable-compile-macros
python waf build
python waf install
```

## Running ITSDAQ

17. Ensure that the environment variables SCTDB_USER (institution identifier) and ITSDAQ_LOCATION (machine identifier) are set as required.

18. Create pipes to communicate with the Nexys board:
```
mkfifo /tmp/hsioPipe.toHsio
mkfifo /tmp/hsioPipe.fromHsio
```
19. Start the background process which uses these pipes. The executable is located in `bin/hsioPipe` in the `itsdaq-sw` directory, and must be run as root:
```
sudo itsdaq-sw/bin/hsioPipe --eth p1p1,e0:dd:cc:bb:aa:00 --file /tmp/hsioPipe.toHsio,/tmp/hsioPipe.fromHsio
```

(The MAC address above is hardcoded in the board's firmware, except for the last two digits, which can be varied using jumpers.)

20. It should now be possible to execute `./RUNITSDAQ.sh` from the `itsdaq-sw` directory.

21. From the DCS menu, it should be possible to select `LV On` and `LV Off` to turn the LV power supply on and off, as a test.