---
sidebar_position: 2
title: "Interfaces, Peripherals, and Drivers"
description: "Common questions and troubleshooting for interfaces, peripherals, and drivers"
---

# Interfaces, Peripherals, and Drivers

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Common Questions

### 40-PIN Interface

#### Q1: Does the development board support using VDD_5V on the 40PIN header as a power input?
**A:** Development boards with version V1.2 and above support this feature. You can usually confirm the version by checking the silkscreen on the PCB. Proceed with caution and verify that your board version actually supports this function. An incorrect power supply method may cause hardware damage.

#### Q2: Does the development board support controlling 40-PIN GPIO interfaces using C/C++?
**A:** Yes, it is supported. You can refer to related articles and code examples in the D-Robotics developer community forum, for example:
* C/C++ GPIO libraries: Prefer the interfaces and examples provided in the current documentation and SDK.
* Consult the GPIO development chapter in the official documentation for your RDK model. It usually provides low-level operation methods or recommended libraries.

### Serial Port

#### Q3: After powering on the development board, no logs appear on the debug serial port. What should I do?
**A:** Follow these troubleshooting steps:
1.  **Power indicator:** Check whether the red power indicator on the development board is lit normally. If not, resolve the power supply issue first.
2.  **Serial cable connection:**
    * Ensure the debug serial cable (usually one end connected to the board DEBUG port and the other end connected to a USB-to-serial module) is connected correctly.
    * Pay special attention to the TX, RX, and GND wiring between the USB-to-serial module and the board DEBUG port (usually module TX to board RX, module RX to board TX, and module GND to board GND).
    * Refer to the connection diagrams in the official documentation sections on "Debug Serial Port" or "Remote Login".
3.  **Serial terminal software configuration:**
    * Ensure the serial terminal software on your PC (such as PuTTY, MobaXterm, minicom, SecureCRT, etc.) is configured correctly. The typical debug serial port settings for RDK boards are:
        * **Baud rate:** 921600 (This is a high-speed baud rate. Some older models or specific scenarios may use 115200. Refer to your board documentation.)
        * **Data bits:** 8
        * **Stop bits:** 1
        * **Parity:** None
        * **Flow control:** None
    * Serial port (COM Port): Ensure you select the correct COM port recognized in Device Manager after connecting the USB-to-serial module.
    <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/08_FAQ/image/interface/image-20221124200013163.png" alt="Example of serial terminal parameter configuration" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
4.  **USB-to-serial module driver:** Ensure the driver for the USB-to-serial module is installed correctly on your PC.
5.  **Try another serial module or USB port:** Rule out faults in the module or USB interface.

### Network Interface

#### Q4: The development board is connected to the network but cannot access the Internet. How should I handle this?
**A:**
1.  **Check the physical connection:**
    * **Wired network:** Ensure the Ethernet cable is connected correctly to the board's Ethernet port and the router/switch, and that the corresponding port indicator status is normal.
    * **Wireless network:** Ensure you are connected to the correct Wi-Fi SSID and that the password is entered correctly.
2.  **IP address configuration:**
    * **DHCP auto-assignment:** In most cases, the network should be configured to obtain an IP address automatically via DHCP. Check whether the router's DHCP service is working normally and whether the board has successfully obtained an IP address (use the `ifconfig` or `ip addr` command to verify).
    * **Static IP:** If you configured a static IP address, ensure the IP address, subnet mask, gateway address, and DNS server addresses are all configured correctly and match your LAN environment.
3.  **Gateway and DNS check:**
    * Ensure the board has obtained or been configured with the correct gateway address (usually the router IP address).
    * Ensure valid DNS server addresses are configured (you can test with public DNS servers such as `8.8.8.8` or `114.114.114.114`). Use commands such as `ping www.baidu.com` to test DNS resolution and external network connectivity.
4.  **Check network status:**
    * Use `ifconfig` or `ip addr` to view network interface status and IP configuration.
    * Use `route -n` to view routing table information.
    * Use `ping <网关IP>` to test connectivity to the gateway.
5.  **Refer to official documentation:** For detailed network configuration steps and troubleshooting methods, refer to the "Network Configuration" section in the official documentation.
    <DocScope products="RDK S100">
    [RDK S100 Network Configuration](/System_configuration/network_config)
    </DocScope>

#### Q5: The development board cannot be connected remotely via SSH. What could be the cause?
**A:**
* **Message `Connection timed out`:**
    * **Cause:** This usually indicates a network communication issue. Your PC cannot find or connect to the SSH service port on the development board (default port 22) over the network.
    * **Troubleshooting:**
        1.  Confirm that the development board is powered on and successfully connected to the network (wired or wireless).
        2.  Confirm that you know the correct IP address of the development board.
        3.  On your PC, try `ping <开发板IP地址>` to see whether it responds. If ping fails, resolve the network connection issue first (check IP configuration, Ethernet cable, Wi-Fi connection, router settings, firewall, etc.).
        4.  Confirm that the SSH service (`sshd`) is running on the development board. After logging in via the serial port, run `sudo systemctl status ssh` or `ps aux | grep sshd` to check. If it is not running, try starting it with `sudo systemctl start ssh`.
        5.  Check whether a firewall on your PC or in the network is blocking connections to port 22 on the development board.
    * **Reference:** [SSH Login](../01_Quick_start/03_install_os_and_setup/05_remote_login.md) section.

* **Message `Authentication failed` or `Permission denied, please try again.`:**
    * **Cause:** This indicates that the network connection has been established, but the username or password you provided is incorrect and the SSH server rejected your login request.
    * **Troubleshooting:**
        1.  Carefully verify that the username you entered is correct (for example, `sunrise`, `root`, `hobot`, etc., depending on your system image and configuration).
        2.  Carefully verify that the password you entered is correct, paying attention to case sensitivity.
        3.  Try using the board's default account and password (if they have not been changed).
    <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/08_FAQ/image/interface/image-20221124201544978.png" alt="Example of SSH authentication failure" style={{ width: '50%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

#### Q6: When using wireless networking, the connection is unstable or the transfer speed is slow. What should I do?
**A:**
1.  **Signal strength and interference:**
    * The onboard Wi-Fi antenna performance of the development board may be limited, especially when there is a metal enclosure, large heatsink, or interference from other electronic devices. Wi-Fi signal strength may be reduced.
    * **Solution:** If your development board supports an external Wi-Fi antenna (usually with an IPEX or SMA connector), it is strongly recommended to **install an external Wi-Fi antenna** to improve signal reception and connection stability.
2.  **Router location and channel:**
    * Place the development board as close to the wireless router as possible and reduce physical obstacles.
    * Try changing the Wi-Fi channel in the router settings to avoid crowded channels from other wireless signals nearby.
3.  **Driver and firmware:** Ensure the Wi-Fi module driver and firmware on the development board are up to date or stable (usually provided through system updates).
4.  **Network load:** Check whether other devices on the LAN are consuming a large amount of bandwidth.
5.  **2.4GHz vs 5GHz:** If both your development board and router support 5GHz Wi-Fi, try connecting to the 5GHz band. It usually has less interference and higher speed (but weaker wall penetration than 2.4GHz).

#### Q7: Wireless networking does not work, and the `wlan0` device (or similar wireless network interface name) cannot be found with the `ifconfig` command. How should I handle this?
**A:** If the output of `ifconfig` or `ip addr` does not show a wireless network interface (such as `wlan0`), possible causes and solutions include:
1.  **Wireless module soft-disabled (RFKill):**
    * The system may have disabled the wireless module at the software level through the RFKill mechanism.
    * **Solution:** Try running the following commands to unblock WLAN:
        ```bash
        sudo rfkill unblock wlan
        # Or sudo rfkill unblock all
        ```
        Then use `ifconfig -a` or `ip link show` again to check whether the interface appears.
2.  **Driver issue:**
    * The wireless module driver may not be loaded correctly or may not be working properly. Check the kernel log (`dmesg | grep -i wlan` or `dmesg | grep -i wifi`) for related error messages.
    * Ensure the correct driver and firmware for the wireless chip are installed (usually provided by packages such as `hobot-wifi`).
3.  **Hardware issue:** In rare cases, the wireless module itself may be faulty.
4.  **System image or configuration issue:** Ensure the system image you are using supports the onboard wireless module and that the related kernel configuration is enabled.

### USB Interface

#### Q8: After connecting a USB camera to the development board, what is the default device node?
**A:** On RDK boards, when you connect a standard UVC (USB Video Class) camera, the video device node created in the Linux system is usually **not** the common `/dev/video0` seen on PCs.
* **The default device node is usually: `/dev/video8`**
* It may also be `/dev/video9`, `/dev/video10`, etc., if there are other video devices or multiple USB cameras in the system.

After connecting the USB camera, run `ls /dev/video*` to view the actual device nodes generated. When using the camera in programs such as OpenCV, specify the correct device node number (for example, `cv2.VideoCapture(8)`).

#### Q9: After inserting a USB camera into the development board, the expected `/dev/video8` (or other) device node is not created. What should I do?
**A:**
1.  **Confirm that the USB camera itself is working:**
    * Connect the USB camera to a PC and check whether it is recognized and works correctly. This helps determine whether the issue is with the camera or the board.
2.  **Check the USB connection:**
    * Ensure the USB camera is firmly inserted into the development board's USB Host port.
    * Try replugging the camera or switching to another USB Host port on the board (if the board has multiple ports).
3.  **Avoid Micro USB port conflicts (for specific boards):**
    * On some development boards, the Micro USB port may be used for system debugging, ADB, or USB Device functionality. **When this Micro USB port is connected to a PC via a data cable, it may affect the functionality of other USB Host ports on the board or the enumeration of USB devices**.
    * **Solution:** If the Micro USB port is connected to a data cable (for example, for serial debugging or ADB), try **disconnecting that Micro USB data cable** and then test whether the USB camera can be recognized.
4.  **Check the kernel log:**
    * After inserting the USB camera, immediately log in to the board via serial port or SSH and run `dmesg | tail` to view the latest kernel log. The log usually contains detailed information about USB device insertion, recognition, driver loading, or failure.
5.  **USB power supply issue:**
    * Some high-power USB cameras may require sufficient current from the USB port. If the development board USB port cannot supply enough power (uncommon for standard UVC cameras), recognition may fail. Try connecting the camera through a USB hub with independent power.
6.  **Driver compatibility:**
    * Most USB cameras follow the UVC standard, and the RDK Linux kernel usually includes the UVC driver built in. However, a very small number of non-standard or special USB cameras may have driver compatibility issues.

#### Q10: After connecting a USB game controller (Gamepad/Joystick) to the development board, it does not work and no `/dev/input/js0` device node is created. How can I resolve this?
**A:** If no `/dev/input/jsX` (such as `js0`) device node is automatically created after connecting a USB game controller, the corresponding kernel driver or userspace tools are usually missing.
1.  **Update the system:** First, ensure your development board system is up to date, because newer systems may include more driver support.
    ```bash
    sudo apt update && sudo apt upgrade
    ```
2.  **Load the kernel driver module:** Game controllers usually require the `joydev` kernel module. Try loading it manually:
    ```bash
    sudo modprobe joydev
    # Or sudo modprobe -a joydev (try loading all related modules)
    ```
    After loading, check again whether `jsX` devices appear under the `/dev/input/` directory.
3.  **Install test tools (joystick package):** To facilitate testing and using the controller, install the `joystick` package, which includes some userspace tools.
    ```bash
    sudo apt install joystick
    ```
4.  **Test the controller:** After installing the `joystick` package, if the `/dev/input/js0` (or other `jsX`) device node exists, use the `jstest` command to test whether the controller buttons and axes can be read correctly:
    ```bash
    jstest /dev/input/js0
    ```
    While `jstest` is running, press buttons or move the joystick. You should see corresponding event output in the terminal.
5.  **Check the kernel log:** If the steps above do not work, check the `dmesg` log after inserting the controller for error messages related to USB device recognition or driver loading.

### MIPI CSI Interface

#### Q11: After connecting a MIPI camera to the development board, it does not work and the `i2cdetect` command cannot detect the camera's I2C address. What could be the cause?
**A:**
1.  **Incorrect camera connection:**
    * **FPC cable orientation:** MIPI cameras are connected via FPC flexible cables. Make sure the cable is inserted in the correct orientation (usually the blue reinforcement side on both ends of the cable should face the latch side of the connector, or follow the markings on the board and camera module). Incorrect insertion will prevent communication.
    * **Connector locking:** Ensure the FPC cable is fully inserted into the connector and that the latches on both sides of the connector are securely locked.
    * **Port matching:** If the board has multiple MIPI CSI interfaces, ensure the camera is connected to the interface specified in your software configuration or device tree.
    * **Reference documentation:** Carefully review the "MIPI Camera" connection section in the hardware manual or quick start guide for your RDK board model to confirm connection details.
        <DocScope products="RDK S100">
        [RDK S100 MIPI Camera](/Quick_start/hardware_introduction/rdk_s100/rdk_camera_expansion_board/rdk_camera_expansion_board)
        </DocScope>
2.  **Do not hot-plug:**
    * **Never plug or unplug a MIPI camera while the development board is powered on!** Hot-plugging can easily cause short-circuit damage to the camera module or the board's MIPI interface circuit due to instantaneous current surges or incorrect pin contact order.
3.  **I2C bus and address:**
    * Confirm that the `<bus_number>` in the `i2cdetect -y -r <bus_number>` command you use is the I2C bus number to which the camera is actually connected. Different MIPI interfaces may correspond to different I2C buses.
    * Confirm that you know the correct I2C slave address of the camera module.
4.  **Camera power supply or clock issue:** Ensure the camera module receives the correct power supply and that the MIPI clock signal is normal.
5.  **Camera module or FPC cable damage:** If you have checked all the factors above and still cannot detect the device, the camera module itself or the FPC cable may be physically damaged.
6.  **Device tree configuration:** Ensure the Linux kernel device tree correctly configures the MIPI interface and the driver information for the connected camera model.

### Display Interface

#### Q12: What resolutions does the development board's HDMI interface support?
**A:** The specific resolution types supported by the HDMI interface on RDK development boards vary depending on the **board model, SoC model, and the RDK OS system version running on the board**.
* **General support:** Most RDK boards support at least some common resolutions, such as:
    * 1920x1080 (1080p) @ 60Hz/50Hz/30Hz
    * 1280x720 (720p) @ 60Hz/50Hz
    * Lower resolutions such as 640x480, 800x600, etc.
* **Specific models and versions:**
    * Newer versions of RDK OS usually introduce support for more resolution and refresh rate combinations.
    * Boards in different performance tiers differ in HDMI output capability (such as whether 4K resolution is supported).
* **Query methods:**
    1.  **Official documentation:** The most accurate information source is the official User Manual or Hardware Specification for your specific RDK board model and system version, in the section on "HDMI Interface" or the display subsystem.
    2.  **In-system query (if a display is connected):**
        * If the board is connected to a display and can boot into the Linux system (for example, the Desktop edition), you can sometimes use the `xrandr` command (in an X Window environment) to view the resolution modes supported by the currently active output.
        * Check the kernel boot log (`dmesg | grep -i hdmi` or `dmesg | grep -i drm`). It sometimes prints the display modes detected during display driver initialization.
    3.  **`srpi-config` tool:** In some RDK system versions, the `srpi-config` tool may allow you to view or configure HDMI output resolution.

    If you encounter compatibility issues with a specific display, in addition to checking resolution, consider whether the board can correctly parse the display's EDID information.

<DocScope products="RDK S100">

### GPIO Expansion Chip

#### Q13: Are GPIO0–GPIO9 on the 40PIN header native SoC pins? What are the limitations for high-speed toggling or precise timing?
**A:** No, they are not native pins. On the S100 40PIN header, `40PIN_GPIO0_3V3` through `40PIN_GPIO9_3V3` (10 GPIOs in total) are **provided by an onboard GPIO expansion IC (TPT2955x series, I2C interface)** and are not SoC-native GPIOs. The IC has internal 100K pull-up resistors by default.
* **Speed limitation:** The expansion IC is controlled over the I2C bus (`i2c-0`, slave address `0x27`). Every level toggle requires an I2C transfer, and the measured toggle rate is far lower than native GPIO, so it cannot be used for microsecond-level precise timing or bit-bang protocols.
* **Use cases:** LED indication, button detection, low-speed chip-select/reset control, and other outputs or inputs that are not sensitive to speed.
* **High-performance alternatives:**
    * For **hardware PWM** output, use the `LPWM1` pin on the 40PIN header (Pin 32/33, a SoC-native LPWM controller).
    * For GPIO with higher toggle speed, use SoC-native multiplexed pins on the 40PIN header (for example, pins related to `SPI0`, `I2C4`/`I2C5`, and `PCM0` can be multiplexed as GPIO).
* **Verification method:** Run the following commands on the board to view the gpiochip corresponding to the expansion chip:
    ```bash
    # List all gpiochips and their base/count
    ls /sys/class/gpio/
    for c in /sys/class/gpio/gpiochip*/; do echo "$c: $(cat $c/label)"; done
    ```
    The gpiochip whose label is `tpt29555a` (base 407, 16 channels) is the expansion chip for 40PIN GPIO0–GPIO9 (`gpio-line-names` are `40PIN_GPIO0`…`40PIN_GPIO9`).

</DocScope>

<DocScope products="RDK S100">

### Serial Port Resources and Occupancy

#### Q14: Why can't /dev/ttyS1 be opened or read, and which serial ports can be used to connect my own devices?
**A:** The serial port resources on S100 are fixed. `/dev/ttyS1` has a dedicated purpose, and using it arbitrarily will break Bluetooth functionality:
* **Ownership of each serial port (measured on S100):**

    | Device Node | Ownership | Can connect external devices |
    | --- | --- | --- |
    | `/dev/ttyS0` | Debug console (console=ttyS0) | No |
    | `/dev/ttyS1` | Bluetooth (occupied by `hciattach` used by the `hobot-bluetooth` service) | No |
    | `/dev/ttyS2` | Disabled by default (placeholder node; `/proc/tty/driver/serial` shows `uart:unknown`) | Available after enabling in DTS |
    | `/dev/ttyS3` | Disabled by default (placeholder node) | Available after enabling in DTS |

* **Signs that `ttyS1` is occupied:** While the Bluetooth service is running, `fuser /dev/ttyS1` shows the `hciattach` process; if your own program opens this serial port for read/write at this time, it will interfere with Bluetooth traffic.
* **Correct way to connect external serial devices:**
    1. Use **UART2** on the 40PIN header (`UART2_TX_3V3`/`UART2_RX_3V3`, multiplexed with I2C5 and switched via SW6 DIP switch) with examples such as `test_serial.py`; see [UART Example Documentation](/Demos/peripheral/01_40pin/s100/uart).
    2. Serial ports that are disabled by default (such as `/dev/ttyS2`) can only be used after modifying the device tree to enable them and configuring pinctrl (when not enabled, running `stty -F /dev/ttyS2` reports `Input/output error`); see [UART Driver Development Documentation](/Advanced_development/driver_development/driver_uart_dev).
* **Troubleshooting commands:**
    ```bash
    # Check whether the UART is in use
    fuser /dev/ttyS1
    # Check whether the Bluetooth service is using ttyS1
    systemctl status hobot-bluetooth
    ps aux | grep hciattach
    ```

</DocScope>

<DocScope products="RDK S100">

### Bluetooth and Wireless Modules

#### Q15: When running the mbt command manually, it reports environtment set MBT_TRANSPORT not found. How do I fix this?
**A:** The `mbt` tool depends on two environment variables. If they are not exported, it exits with an error directly:
```bash
export MBT_TRANSPORT=/dev/ttyS1      # UART port for mbt communication
export MBT_REG_ON_GPIO=427           # Bluetooth module enable/reset GPIO
```
After exporting them, run commands such as `mbt download` and `mbt update_baudrate`. The system-provided `startbt.sh` already contains these two export lines, so automatic service initialization is unaffected; you only need to export them yourself when running mbt manually. For the complete manual initialization process, see [Bluetooth Initialization Instructions](/Advanced_development/system_software/bluetooth_init).

#### Q16: I plugged in a USB wireless receiver, but Bluetooth still does not respond. Is it a board problem?
**A:** First confirm whether the inserted device is a **Bluetooth dongle** or a **2.4G wireless keyboard/mouse receiver**; they look similar but are completely different:
* **How to identify:** After inserting it, run `lsusb` and check the device's Class field:
    ```bash
    lsusb
    ```
    * **Bluetooth dongle:** Class is `e0` (Wireless Controller); after insertion it is taken over by the `btusb` driver and creates `hci0`.
    * **2.4G keyboard/mouse receiver:** Class is `03` (HID), bound to the `usbhid` driver, and only used for its own keyboard/mouse communication. It is unrelated to the Bluetooth stack and **does not trigger any Bluetooth initialization**.
* **Board-side verification:** The S100 kernel includes the `btusb` driver module. A standard Bluetooth dongle with Class e0 can be recognized when inserted, with no additional driver installation required.
* **S100 onboard module:** S100 connects an external Wi-Fi/Bluetooth combo module (AzureWave CYW55560) through the J17 M.2 Key E interface. Bluetooth uses UART rather than USB, so it does not occupy a USB port and does not require a USB dongle.

#### Q17: hci0 fails to start, and the hobot-bluetooth service keeps hanging or restarting repeatedly. What should I do?
**A:** Bluetooth on S100 runs over UART (M.2 Key E combo module), so a stuck service is basically a module hardware link issue:
1.  **Confirm the module is seated:** Check whether the Wi-Fi/Bluetooth combo module in the J17 M.2 Key E slot is inserted tightly, whether the fixing screw is tightened, and whether both antennas are connected properly (U.FL connectors loosen easily).
2.  **Check where the service is stuck:**
    ```bash
    systemctl status hobot-bluetooth
    journalctl -u hobot-bluetooth -e
    ```
    * Stuck at `mbt download ... CYW55560A1.hcd` retrying repeatedly: the firmware download cannot complete and the module does not respond, which basically means the module is not connected properly or is damaged.
    * `hciattach` starts but `hciconfig hci0 up` fails: check `dmesg | grep -iE "hci|ttyS1"`.
3.  **Output when the module is normal:** The service log shows `[BT_INIT] UART Bluetooth initialized`, and `hciconfig` displays `hci0 ... UP RUNNING PSCAN ISCAN`, `Bus: UART`.

</DocScope>

<DocScope products="RDK S100">

### USB Interface (Multiple Devices)

#### Q18: Can two USB cameras be used at the same time?
**A:** Yes, but you need to limit the bandwidth usage of the `uvcvideo` driver; otherwise the second camera may fail to enumerate or work unstably:
```bash
rmmod uvcvideo
modprobe uvcvideo quirks=128
```
After this, connect the two USB cameras. For detailed connection steps and restrictions, see the dual-camera FAQ in [USB Camera Example Documentation](/Demos/peripheral/camera/usb_camera).

</DocScope>

<DocScope products="RDK S100">

### IMU

#### Q19: In /dev/iio:deviceX, how do I distinguish the accelerometer from the gyroscope?
**A:** The ICM42688 on the S100 camera expansion board is under the IIO subsystem. The gyroscope and accelerometer of the same chip are **two independent IIO devices**:
* **How to identify:**
    ```bash
    ls /dev/iio:device*
    cat /sys/bus/iio/devices/iio:device0/name
    cat /sys/bus/iio/devices/iio:device1/name
    ```
    Measured mapping (S100 + ICM42688):
    * `iio:device0` — gyroscope (`icm42688-gyro`)
    * `iio:device1` — accelerometer (`icm42688-accel`)
    * `iio:device2` — fsync (`icm42688-fsync`)
* **Direct data reading:** Use the `sample_imu_iio` example program; the `-n` option selects the module model (for example, `-n icm42688`). For usage, see [IMU Example Documentation](/Demos/peripheral/imu/s100_imu).

#### Q20: Running sample_imu_input reports No such file or directory. How do I troubleshoot this?
**A:** This example relies on the input event node exposed by the driver. This error generally means **the IMU model on the current board does not use the input reporting path**:
1.  **Confirm the input event node:**
    ```bash
    ls /dev/input/
    cat /proc/bus/input/devices
    ```
    If no IMU-related event device can be found, the current IMU (such as ICM42688) uses the IIO path; use `sample_imu_iio` instead.
2.  **Distinguish the two reading methods:**
    * IIO method (`/dev/iio:deviceX`): suitable for IMUs reported through the IIO subsystem, such as ICM42688.
    * input method (`/dev/input/eventX`): relies on the driver reporting data as MSC events; actual support depends on the module.
3.  **Detailed description:** See [IMU Example Documentation](/Demos/peripheral/imu/s100_imu).

</DocScope>

<DocScope products="RDK S600">

### Expansion Interfaces and Self-Locking Connectors

#### Q21: Can DuPont wires be plugged directly into the S600 expansion interfaces?
**A:** No. The S600 expansion interfaces (two 10-pin, one 12-pin, and one 14-pin) are all **1.25mm pitch self-locking wire-to-board connectors** (such as the Xingkun X1251WRS series):
* **Wiring method:** Use matching self-locking plugs (housing + crimp terminals) and crimp wires before plugging in. DuPont wires (2.54mm pitch) do not match physically and cannot be inserted directly.
* **Advantages of the self-locking structure:** The plug locks automatically after insertion, preventing loosening due to vibration or pulling, which suits motion scenarios such as robots.
* **Note the voltage level:** When the PCM pins on J19 (PCM+I2C) are multiplexed as GPIO, they are at **1.8V level**. Before wiring, confirm that the external device's level matches; never connect 5V.

#### Q22: The GPIO example runs, but nothing is printed on the serial port and the pin level does not change. Is this a program problem?
**A:** In most cases, it is not a program problem but a wiring or voltage-level issue:
1.  **The example itself prints nothing:** Examples such as `simple_out.py` only toggle the output pin level and print no content; `simple_input.py`, `button_led.py`, etc. print only when the **input level changes**, and produce no output when the level does not change.
2.  **Input pin floating:** When floating, the level is uncertain and readings jump randomly or do not change. Connect it to a defined level (GND or 1.8V); note that the S600 expansion interfaces do not provide a 1.8V power output, so you need to supply it from `VDDIO_MCU_1V8` on J15.
3.  **No measurement point on output pins:** Connect a multimeter (with the other lead to GND) or an LED to the output pin to observe 0V/1.8V transitions.
4.  **Prompt says the pin is already occupied:** The GPIO is being used by another process; end the occupying process and retry. When the example exits, it automatically calls `GPIO.cleanup()` to release the pin.

</DocScope>

<DocScope products="RDK S600">

### CAN Interface

#### Q23: Do I need to connect an external 120Ω termination resistor for the S600 CAN bus?
**A:** No. S600 controls whether the onboard 120Ω termination resistors are connected through DIP switches:
* **MCU domain CAN (J16, 12-Pin, 5 channels):** SW6 DIP switches control the 120Ω resistors of MCU-CAN1 to CAN5 respectively. ON = connected, OFF = disconnected.
* **MAIN domain CAN (J17, 10-Pin, 4 channels):** SW7 DIP switches control the 120Ω resistors of MAIN-CAN1 to CAN4 respectively.
* **Typical usage:** Set the DIP switches at both ends of the bus to ON (termination resistors connected) and keep intermediate nodes OFF. Design the number of nodes and topology according to the CAN specification.

</DocScope>

<DocScope products="RDK S600">

### IMU (RDK S600)

#### Q24: The IMU is not detected on S600 and the program exits directly. What should I do, and how do I read a non-default model?
**A:** The S600 IMU (BMI088) is located on the **MCU Port expansion board** and communicates over the SPI-13 bus:
* **Not detected (`Error: init IMU 'bmi08x' failed !!! Quit Now`):**
    1. Confirm that the MCU Port expansion board is connected correctly (the LINK green LED on the expansion board stays on to indicate normal connection and 5V power supply).
    2. Check whether `iio:device*` nodes exist under `/sys/bus/iio/devices/` to confirm that the IIO driver is loaded.
* **Reading a non-default model:** The program uses `bmi08x` by default. Other models (such as ICM42688) are specified with the `-n` parameter; supported values are `bmi08x`, `icm42688-gyro`, and `icm42688-accel`.

</DocScope>

<DocScope products="RDK S600">

### PCIe and Peripherals

#### Q25: After S600 boots, the NVMe drive or PCIe devices are unavailable, and dmesg reports a boardid-related error. What could be the cause?
**A:** This is a typical symptom of the S600 board-level boardid mechanism not matching:
* **Symptom:** The PCIe driver `hobot-pcie-rc` is not loaded automatically, and `dmesg` shows `Unsupported boardid:0x..., PCIE not Initialized!`.
* **Cause:** The boardid value does not match a branch registered in `hobot-loadko.sh`. This commonly happens when the boardid after hardware customization has not been registered, or when the boardid registered on the MCU, U-Boot, and Kernel sides is inconsistent.
* **Troubleshooting steps:**
    ```bash
    # 1. View the actual boardid
    cat /sys/class/boardinfo/adc_boardid
    # 2. Compare the boardid printed in the SBL/U-Boot logs to check whether all three sources match
    ```
* **Solution:** Add the branch for the custom boardid in `hobot-loadko.sh`, or correct the boardid definitions on all three sides. For details, see [RDK S600 Hardware Bring-Up](/Advanced_development/board_bringup/rdk_s600_bringup).

</DocScope>
