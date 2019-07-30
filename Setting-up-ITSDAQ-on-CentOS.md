The following instructions are based on those at:
* http://www.ni.com/product-documentation/54754/en/
* https://twiki.cern.ch/twiki/bin/viewauth/Atlas/ITSDAQHvLvInterlock

Tested on CentOS 7 with kernel version 3.10.0-957.21.2.el7.x86_64, ROOT version 6.16/00 and Python 2.7.16.

## Installation of NI-VISA drivers

This section is not needed if you are using the new VISA-less driver.

1. From the Supporting Files on [the driver download page](http://www.ni.com/download/ni-linux-device-drivers-2018/7664/en/), download the following. (The main file `NI Linux Device Drivers.zip` contains the RPM packages for all distributions.)
  * the repository addon, called `rpm_DISTRIBUTION.rpm`, where DISTRIBUTION corresponds to your distribution (e.g. rpm_RHEL7CentOS7.rpm).
  * `DriverUpdates.zip`

2. Install the NI repository addon:
`sudo rpm -i rpm_RHEL7CentOS7.rpm`

3. To access more recent device drivers, NI says that a repository update must be installed. To do this, extract `DriverUpdates.zip` and select the file appropriate to your distribution (e.g. `ni-pxiplatformservices-18.1.0_RHEL7CentOS7.rpm`). Install this as in step 2.

4. Install NI-VISA packages. (Some of these may not be necessary):  
`sudo yum install nivisa nivisa-devel nivisa-config ni-488.2 ni-daqmx ni-visa-interactive-control`

5. Ensure that the kernel is up-to-date (May not be necessary):
`sudo yum update`

6. Reboot the machine.

7. Run `sudo dkms autoinstall`. This step will need to be repeated every time the kernel is updated, because NI-VISA includes various kernel modules which need to be rebuilt. (On one system this was tested on, this step fails with the error `niswdk/18.1.1f1 autoinstall failed due to missing dependencies: nicdrk niscdk`, but this doesn't seem to matter.)

## Setting up permissions

8. udev rules are needed to make the virtual serial ports accessible to non-root users. Place the following in a new file, `/etc/udev/rules.d/99-itsdaq.rules`, and then run `sudo udevadm control --reload-rules && udevadm trigger`.
```
KERNEL=="ttyACM0", SUBSYSTEM=="tty", MODE="0666"
KERNEL=="ttyACM1", SUBSYSTEM=="tty", MODE="0666"
KERNEL=="ttyACM2", SUBSYSTEM=="tty", MODE="0666"
KERNEL=="ttyACM3", SUBSYSTEM=="tty", MODE="0666"
KERNEL=="ttyUSB0", SUBSYSTEM=="tty", MODE="0666"
KERNEL=="ttyUSB1", SUBSYSTEM=="tty", MODE="0666"
KERNEL=="ttyUSB2", SUBSYSTEM=="tty", MODE="0666"
KERNEL=="ttyUSB3", SUBSYSTEM=="tty", MODE="0666"
KERNEL=="ttyS0", SUBSYSTEM=="tty", MODE="0666"
KERNEL=="ttyS1", SUBSYSTEM=="tty", MODE="0666"
KERNEL=="ttyS2", SUBSYSTEM=="tty", MODE="0666"
KERNEL=="ttyS3", SUBSYSTEM=="tty", MODE="0666"
```
9. To access serial ports it is also probably necessary to add the user to the `dialout` group:
`sudo usermod -aG dialout your_username`

10. You must now log out and log back in again to apply the group changes. (A reboot shouldn't, in theory, be required to apply either the udev rules or the group changes, but on our system we had to reboot to apply udev rules properly.)

## Compiling ITSDAQ

11. Ensure that ROOT is in the PATH.

12. Enter the `itsdaq-sw` directory.

13. It is now necessary to find out which port the LV supply is connected at.

When using NI-VISA, this can be done by running `NIvisaic` (GUI), `visaconf` (GUI) or `lsni` (CLI) with the power supply on and off; the power supply is the entry which disappears when it is turned off. On our system this was `ASRL5::INSTR`.

When not using NI-VISA, this can be done by running `ls /dev/tty*` (CLI) with the power supply on and off; again, the power supply is the entry which disappears. Serial port connections appear as `/dev/ttyS*`, serial-over-USB connections appear as `/dev/ttyACM*`, and connections through a serial-to-USB adapter appear as `/dev/ttyUSB*`.

For USB connections (/dev/ttyACMx and /dev/ttyUSBx), _x_ may change. It is recommended to locate the device's entry in `/dev/serial/by-id/` (it should be obvious from the file name which file corresponds to which device, e.g. `/dev/serial/by-id/usb-TTi_MX_Series_PSU_483216-if00`), and use this instead of `/dev/ttyACM0` or `/dev/ttyUSB0`, as this is persistent.

When the power supply is turned off and on again, it may disappear and not reappear in the NI device list (likewise, `/dev/ttyACM0` may disappear and not reappear). Unplugging it from the computer and reinserting the cable, possibly also restarting the supply again, may fix this. Unfortunately, there is no straightforward solution for this.

You may need to return to step 8 and add a udev rule for the device if it isn't one of those already listed there. Conversely, you may remove any udev rule you are not actually using if you wish (though, as the device name can change unpredictably when disconnecting and reconnecting the device, it is best to keep all the rules from step 8).

Note also that, for LV power supplies, ITSDAQ is capable of detecting which model is connected (e.g. TTi MX180TP vs TTi TSX3510P), but to do so it needs to be able to send and receive data from the supply. (For HV supplies, there is no such automatic detection.) It therefore makes a reasonable guess at what the serial port settings may be (9600 baud, 8 bits, no parity, 1 stop bit). If these are different, and you cannot change them on the supply itself, you will need to account for it in the code. The relevant files are likely to be `macros/LoadSupplies.cpp`, `ttidll/TTi.cpp` (for LV supplies), and `khvdll/TkHV.cpp` (for most HV supplies).

14. Make sure that the file `SCTDAQ_VAR/config/power_supplies.json` exists. If not, copy `power_supplies.example.json` from the root of the ITSDAQ source tree. Then edit the file as appropriate: make sure that it contains only those supplies which are actually connected, or ITSDAQ will fail to run.

15. Now recompile ITSDAQ. Omit `--enable-visa` if you do not wish to use VISA.
```
python waf clean
python waf configure --enable-visa --with-boost=/usr/lib64/  --enable-tests --enable-compile-macros
python waf build
python waf install
```

## Running ITSDAQ

16. Ensure that the environment variables SCTDB_USER (institution identifier) and ITSDAQ_LOCATION (machine identifier) are set as required.

17. Create pipes to communicate with the Nexys board:
```
mkfifo /tmp/hsioPipe.toHsio
mkfifo /tmp/hsioPipe.fromHsio
```
18. Start the background process which uses these pipes. The executable is located in `bin/hsioPipe` in the `itsdaq-sw` directory, and must be run as root:
```
sudo itsdaq-sw/bin/hsioPipe --eth p1p1,e0:dd:cc:bb:aa:00 --file /tmp/hsioPipe.toHsio,/tmp/hsioPipe.fromHsio
```
The MAC address above is hardcoded in the board's firmware, except for the last two digits, which can be varied using switches.

`p1p1` is the name of the Ethernet adapter to which the Nexys DAQ board is connected, on our system. On your system, it can be found by running `ifconfig` from the command line and trying the values shown (typically these are of the forms `eth0`, `eth1`, `enp4s0f0`, `enp5s0`, etc., but not `lo` or anything that is obviously a Wi-Fi connection).

19. It should now be possible to execute `./RUNITSDAQ.sh` from the `itsdaq-sw` directory.

20. From the DCS menu, it should be possible to select `LV On` and `LV Off` to turn the LV power supply on and off, as a test.