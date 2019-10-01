The following instructions are based on those at:
* http://www.ni.com/product-documentation/54754/en/
* https://twiki.cern.ch/twiki/bin/viewauth/Atlas/ITSDAQHvLvInterlock

Tested on CentOS 7 with kernel version 3.10.0-957.21.2.el7.x86_64, ROOT version 6.16/00, and Python 2.7.16.
This guide assumes that the new VISA-less serial driver in ITSDAQ is available.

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

8. To access serial ports it is necessary to add your user account to the `dialout` group:
`sudo usermod -aG dialout your_username`

9. Now log out and log back in again to apply the group changes.

## Compiling ITSDAQ

10. Ensure that ROOT is in the PATH.

11. Enter the `itsdaq-sw` directory.

12. Two hard-coded constants in `macros/Stavelet.cpp` determine how power supplies are loaded. These are `lvtype` and `hvtype`. Setting them to 0 stops supplies from being loaded automatically, and setting them to positive values selects various hard-coded setups. For the purposes of this guide, ensure they are both set to -1. This causes the power supply configuration to be loaded from a JSON file - see below.

13. Compile ITSDAQ. Omit `--enable-visa` if you do not wish to use VISA.
```
python waf configure --enable-visa --with-boost=/usr/lib64/  --enable-tests --enable-compile-macros
python waf build
python waf install
```
## Configuring serial devices

14. ITSDAQ usually expects serial devices to be configured in a particular way: a baud rate of 9600, 8 data bits, no parity, 1 stop bit, no flow control, and line feed (`0x0A`) as the termination character. If possible, set these settings on the device itself. Also make sure that the device is in RS-232 mode and not in, e.g., GPIB mode. This step is not applicable to the Cambridge ITk HV supply or the Cambridge Temperature Interlock, whose settings cannot be changed.

If your device has different serial communication settings, and you cannot change them, you will need to account for it in the code. The relevant files are likely to be `macros/LoadSupplies.cpp`, `ttidll/TTi.cpp` (for LV supplies), and `khvdll/TkHV.cpp` (for most HV supplies).

15. It is now necessary to find out which device names in the system represent which serial devices (LV/HV supplies, temperature interlock etc.).

When using NI-VISA, this can be done by running `NIvisaic` (GUI), `visaconf` (GUI) or `lsni` (CLI) with the power supply on and off; the power supply is the entry which disappears when it is turned off. On our system this was `ASRL5::INSTR`.

When not using NI-VISA, the process differs depending on what sort of connection is in use.

If the device is connected to an actual 9-pin serial port, it is located at `/dev/ttyS*`. It is unlikely in this century that a system will have multiple 9-pin serial ports, so it is almost always `/dev/ttyS0`.

If the device is connected with a serial-over-USB connection or a serial-to-USB adaptor, it can be found in the directory `/dev/serial/by-id/`. The name of the device file gives some indication of which file corresponds to which device, e.g.:
* `/dev/serial/by-id/usb-TTi_MX_Series_PSU_483216-if00` is a TTi MX180TP LV PSU connected with a serial-over-USB connection
* `/dev/serial/by-id/usb-FTDI_UT232R_FT2HMJPZ-if00-port0` is a serial-to-USB adaptor
* `/dev/serial/by-id/usb-Arduino_LLC_Arduino_Leonardo-if00` is the Cambridge ITk HV supply (since it is based on an Arduino board)

(In fact, the files in `/dev/serial/by-id/` are symlinks to `/dev/ttyACM*` [for serial-over-USB] or `/dev/ttyUSB*` [for serial-to-USB adaptors], but the file they point to can change between reboots, so it is best to use the symlinks.)

Any ambiguity can be resolved by turning a device off and seeing which device file disappears.

Occasionally NI-VISA devices/Unix device files may disappear and not reappear when a power supply is restarted. This is most likely with USB connections and can usually be resolved by reconnecting the USB cable or restarting the supply repeatedly.

16. Make sure that the file `$SCTDAQ_VAR/config/power_supplies.json` exists. If not, copy `config/power_supplies.json` from the root of the ITSDAQ source tree. Then edit the file as appropriate:
* Make sure that it contains only those supplies which are actually connected, or ITSDAQ will fail to start.
* The `psName` field should contain either a path to a device file (e.g. `/dev/ttyS0`) or a VISA address (e.g. `ASRL5::INSTR`), depending on whether VISA is being used.
* The "channel" field is only relevant to LV supplies, and will be assumed to be 1 if omitted.
* The "deviceType" field is only relevant to HV supplies. 0 (default) corresponds to newer Keithley supplies (2410 and 2657A), 1 corresponds to older Keithley supplies (236, 237, 487), and 2 corresponds to the Cambridge ITk HV supply.

## Running ITSDAQ

17. Ensure that the environment variables SCTDB_USER (institution identifier) and ITSDAQ_LOCATION (machine identifier) are set as required.

18. Create pipes to communicate with the DAQ board (Nexys/Atlys):
```
mkfifo /tmp/hsioPipe.toHsio
mkfifo /tmp/hsioPipe.fromHsio
```
19. Start the background process which uses these pipes. The executable is located in `bin/hsioPipe` in the `itsdaq-sw` directory, and must be run as root:
```
sudo itsdaq-sw/bin/hsioPipe --eth p1p1,e0:dd:cc:bb:aa:00 --file /tmp/hsioPipe.toHsio,/tmp/hsioPipe.fromHsio
```
The MAC address above is hardcoded in the board's firmware, except for the last two digits, which can be varied using the eight switches on the board.

`p1p1` is the name of the Ethernet adapter to which the Nexys DAQ board is connected, on our system. On your system, it can be found by running `ifconfig` from the command line and trying the values shown (typically these are of the forms `eth0`, `eth1`, `enp4s0f0`, `enp5s0`, etc., but not `lo` or anything that is obviously a Wi-Fi connection).

20. Execute `./RUNITSDAQ.sh` from the `itsdaq-sw` directory. If all was configured correctly, ITSDAQ will print some information about the serial devices connected to the console and display the GUI.