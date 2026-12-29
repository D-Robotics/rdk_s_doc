---
sidebar_position: 2
title: "GPIO Application (RDK S100)"
sidebar_products: RDK S100
sidebar_label: "GPIO Application"
description: "Usage and test routines of the RDK S100 GPIO Python library Hobot.GPIO"
---

# GPIO Application

The development board comes pre-installed with the GPIO Python library `Hobot.GPIO`. Users can import the GPIO library with the following command:

```shell
root@ubuntu:~# sudo python3
Python 3.10.12 (main, Feb  4 2025, 14:57:36) [GCC 11.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import Hobot.GPIO as GPIO
>>> GPIO.VERSION
'0.0.2'
>>> GPIO.model
'RDK_S100'
```

:::tip
The pins mentioned below are for illustration only; port values differ across platforms, and the actual situation prevails. You can also directly use the code under the `/app/40pin_samples/` directory, which has been verified on the board.
:::


## Code Location

The GPIO test routines are located in the on-board `/app/40pin_samples/` directory; the related scripts are as follows:

```text
/app/40pin_samples/
├── button_event.py      # Edge event detection example
├── button_interrupt.py  # Handle edge events via interrupts example
├── button_led.py        # Control LED output from button input example
├── gpio_rw_demo.py      # GPIO read/write demo
├── simple_input.py      # GPIO input example
├── simple_out.py        # GPIO output example
└── simple_pwm.py        # PWM output example
```

## Setting the Pin Numbering Scheme

The development board supports 4 pin numbering modes:

- BOARD: physical pin numbers, matching the silkscreen numbers on the development board one-to-one.
- BCM: GPIO naming convention defined for Broadcom SoCs.
- CVM: uses strings instead of numbers, corresponding to the signal names of the CVM / CVB connectors.
- SOC: the corresponding numbers are the internal GPIO pin numbers of the chip.

This document recommends using the `BOARD` numbering mode. The numbering mode is set as follows:
Note: the mode can only be set once each time. To set it again, call `GPIO.cleanup()` first and then set it again.
```python
GPIO.setmode(GPIO.BOARD)
# or
GPIO.setmode(GPIO.BCM)
# or
GPIO.setmode(GPIO.CVM)
# or
GPIO.setmode(GPIO.SOC)
```

Query the current numbering mode:

```python
GPIO.getmode()
```

The program outputs one of `BOARD, BCM, CVM, SOC or None`.

## Warning Messages

In the following cases, running code outputs warning logs, which do not affect normal functionality:

 - The GPIO the user tries to use is already used by another application;
 - Trying to call `GPIO.cleanup` to clean up pins before the mode and channels are set;

To suppress warning messages, use the following command:

```python
GPIO.setwarnings(False)
```

## Pin Configuration

:::info

The RDK S100 40-pin header has the following limitations during use:

- A group of pins on the 40-pin header involves a two-way selection (UART2, I2C5).
- The PCM-related pins on the 40-pin header require toggling the DIP switch to be used.

The pins used by the GPIO examples in this document are as follows:

| Pin | Board Silkscreen | Description |
| --------------- | ------------------ | -------------------------- |
| Pin 23 | `SPI0_CLK_3V3` | SPI0 clock, can be multiplexed as GPIO |
| Pin 24 | `SPI0_CS0_3V3` | SPI0 chip select 0, can be multiplexed as GPIO |
| Pin 37 | `40PIN_GPIO5_3V3` | Provided by GPIO expander IC |
| Pin 15 / 16 | `40PIN_GPIO2_3V3`, `40PIN_GPIO6_3V3` | Provided by GPIO expander IC |

See the figure below for details on the above limitations:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_100_funcreuse_40pin.png" alt="Pin configuration photo" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

For pin definitions, refer to [Pin Configuration and Definitions](/Demos/peripheral/40pin/s100/40pin_define#40pin_define)

:::

Before using GPIO pins, the corresponding configuration is required, as follows:

Set as input:
```python
GPIO.setup(channel, GPIO.IN)
```

Set as output:

```python
GPIO.setup(channel, GPIO.OUT)
```

You can also specify an initial value for the output channel, for example:

```python
GPIO.setup(channel, GPIO.OUT, initial=GPIO.HIGH)
```

Additionally, the tool supports configuring multiple output channels at once, for example:

```python
# set gpio(18,12,13) to output
channels = [18, 12, 13]
GPIO.setup(channels, GPIO.OUT)
```

## Input Operations

To read the value of a channel, use:

```python
GPIO.input(channel)
```

The command returns 0 or 1. 0 represents GPIO.LOW, 1 represents GPIO.HIGH.

## Output Operations

To set the output value of a channel, use:

```python
GPIO.output(channel, state)
```

Where state can be GPIO.LOW or GPIO.HIGH.

## Releasing Pin Occupancy

Before the program exits, it is recommended to perform channel cleanup; use:

```python
GPIO.cleanup()
```

To clean up only specific channels, use:

```python
# Clear a single channel
GPIO.cleanup(channel)
# Clear a group of channels
GPIO.cleanup( (channel1, channel2) )
GPIO.cleanup( [channel1, channel2] )
```

## Checking Pin Status

This function allows you to check the function of the corresponding GPIO channel:

```python
GPIO.gpio_function(channel)
```

This function returns IN or OUT.

## Edge Detection and Interrupts

An edge is a change of an electrical signal `从低到高` (rising edge) or `从高到低` (falling edge). This change can be regarded as the occurrence of an event, which can be used to trigger a CPU interrupt signal.

:::info

On the `RDK S100` platform, the `40-pin` header's `40PIN_GPIO[x]_3V3` pins provided by the I2C expander IO device are not managed by Pinctrl, have no multiplexing functions, and do not support hardware-triggered interrupts. Their numbers in `BOARD` numbering mode are: **11**, **13**, **15**, **16**, **18**, **22**, **29**, **31**, **36**, **37**. We strongly recommend against using these pins to implement interrupts; if they must be used for interrupts, the software supports at most 200 Hz.

For pin definitions, refer to [Pin Configuration and Definitions](/Demos/peripheral/40pin/s100/40pin_define#40pin_define)

:::

The GPIO library provides three methods for detecting input events:

### wait_for_edge() Function

This function blocks the calling thread until the corresponding edge change is detected. The function is called as follows:

```python
GPIO.wait_for_edge(channel, GPIO.RISING)
```

The second parameter specifies the edge to detect, and can be `GPIO.RISING、GPIO.FALLING 或 GPIO.BOTH`. To specify a waiting time, you can set a timeout:

```python
# Timeout is in milliseconds
GPIO.wait_for_edge(channel, GPIO.RISING, timeout=500)
```

If an external signal change occurs within the timeout, the function returns the detected channel number; if a timeout occurs, the function returns None.

### event_detected() Function

This function can be used to periodically check whether an event has occurred since the last call. The function can be set up and called as follows:

```python
# Set rising-edge detection on channel GPIO
GPIO.add_event_detect(channel, GPIO.RISING)
if GPIO.event_detected(channel):
    print("Rising edge event detected")
```

You can detect events of GPIO.RISING, GPIO.FALLING or GPIO.BOTH.

### Running a Callback Function When an Edge Event Is Detected

This function can be used to register a callback function; the callback function runs in a separate processing thread. Usage is as follows:

```python
# define callback function
def callback_fn(channel):
    print("Callback called from channel %s" % channel)

# enable rising detection
GPIO.add_event_detect(channel, GPIO.RISING, callback=callback_fn)
```

If needed, you can also add multiple callbacks as follows:

```python
def callback_one(channel):
    print("First Callback")

def callback_two(channel):
    print("Second Callback")

GPIO.add_event_detect(channel, GPIO.RISING)
GPIO.add_event_callback(channel, callback_one)
GPIO.add_event_callback(channel, callback_two)
```

Since all callback functions run on the same thread, different callbacks run sequentially rather than concurrently.

To prevent the callback function from being invoked multiple times by merging multiple events into one, you can set a debounce time:

```python
# bouncetime unit is ms
GPIO.add_event_detect(channel, GPIO.RISING, callback=callback_fn, bouncetime=200)
```

### Disabling Interrupts

If edge detection is no longer needed, it can be removed as follows:

```python
GPIO.remove_event_detect(channel)
```

## Test Routines

The main test routines are provided under the `/app/40pin_samples/` directory:

| Test Routine | Function | Pin Used (40-pin) |
| --------------------- | ---------------------------------------- | ----------------------------------- |
| `gpio_rw_demo.py` | Read/write demo: `output` mode toggles the output level and prints it; `input` mode reads the input level and prints only when it changes | Output: pin 23 (`SPI0_CLK_3V3`)<br />Input: pin 24 (`SPI0_CS0_3V3`) |
| `simple_out.py` | Output test: toggles the output pin level once per second | Output: pin 37 (`40PIN_GPIO5_3V3`) |
| `simple_input.py` | Input test: reads the input pin level and prints when it changes | Input: pin 37 (`40PIN_GPIO5_3V3`) |
| `button_led.py` | Button-controlled LED: mirrors the input level to the output pin | Output: pin 23 (`SPI0_CLK_3V3`)<br />Input: pin 24 (`SPI0_CS0_3V3`) |
| `button_event.py` | Edge event: detects the falling edge on the input and pulls the output high for 1 second | Output: pin 23 (`SPI0_CLK_3V3`)<br />Input: pin 24 (`SPI0_CS0_3V3`) |
| `button_interrupt.py` | Interrupt: detects the falling edge on the input to trigger a callback; the other two pins output | Input: pin 24 (`SPI0_CS0_3V3`)<br />Output: pin 15 (`40PIN_GPIO2_3V3`), pin 16 (`40PIN_GPIO6_3V3`) |

- GPIO is set to `输出模式`; the output level is toggled every 1 second, which can be used to control an LED blinking cyclically. Test code `simple_out.py`:

```python
#!/usr/bin/env python3
import sys
import signal
import Hobot.GPIO as GPIO
import time


def signal_handler(signal, frame):
    sys.exit(0)


# Define the GPIO channel in use as output_pin


def determine_pins():
    board_id = GPIO.gpio_pin_data.parse_boardid()
    if GPIO.gpio_pin_data.if_s100_40pin(board_id):
        return 37
    else:
        return 26


def main():
    output_pin = determine_pins()
    # Set pin numbering mode to hardware numbering BOARD
    GPIO.setmode(GPIO.BOARD)
    # Set to output mode and initialize to high level
    GPIO.setup(output_pin, GPIO.OUT, initial=GPIO.HIGH)
    # Record current pin state
    curr_value = GPIO.HIGH
    print("Starting demo now! Press CTRL+C to exit")
    try:
        # Toggle the LED every 1 second in a loop
        while True:
            time.sleep(1)
            GPIO.output(output_pin, curr_value)
            curr_value ^= GPIO.HIGH
    finally:
        GPIO.cleanup()


if __name__ == '__main__':
    signal.signal(signal.SIGINT, signal_handler)
    main()
```

- GPIO is set to `输入模式`; the pin level is read by busy polling. Test code `simple_input.py`:

```python
#!/usr/bin/env python3
import sys
import signal
import Hobot.GPIO as GPIO
import time


def signal_handler(signal, frame):
    sys.exit(0)


# Define the GPIO channel in use as input_pin


GPIO.setwarnings(False)


def determine_pins():
    board_id = GPIO.gpio_pin_data.parse_boardid()
    if GPIO.gpio_pin_data.if_s100_40pin(board_id):
        return 37
    else:
        return 26


def main():
    prev_value = None
    input_pin = determine_pins()
    # Set pin numbering mode to hardware numbering BOARD
    GPIO.setmode(GPIO.BOARD)
    # Set to input mode
    GPIO.setup(input_pin, GPIO.IN)

    print("Starting demo now! Press CTRL+C to exit")
    try:
        while True:
            # Read pin level
            value = GPIO.input(input_pin)
            if value != prev_value:
                if value == GPIO.HIGH:
                    value_str = "HIGH"
                else:
                    value_str = "LOW"
                print("Value read from pin {} : {}".format(input_pin, value_str))
                prev_value = value
            time.sleep(1)
    finally:
        GPIO.cleanup()


if __name__=='__main__':
    signal.signal(signal.SIGINT, signal_handler)
    main()

```

- GPIO is set to input mode and captures the rising/falling edge events of a pin. Test code `button_event.py`. This example detects the falling edge of `SPI0_CS0_3V3` (pin 24, input) and then controls `SPI0_CLK_3V3` (pin 23, output):

```python
#!/usr/bin/env python3
import sys
import signal
import Hobot.GPIO as GPIO
import time


def signal_handler(signal, frame):
    sys.exit(0)


# Define the GPIO channels in use:
# led_pin as output, can light up an LED
# but_pin as input, can connect to a button
BOARD_ID_PATH = "/sys/class/boardinfo/adc_boardid"


# Disable warning messages
GPIO.setwarnings(False)


def determine_pins():
    board_id = GPIO.gpio_pin_data.parse_boardid()
    if GPIO.gpio_pin_data.if_s100_40pin(board_id):
        return 23, 24
    else:
        return 26, 27


def main():

    led_pin, but_pin = determine_pins()
    # Set pin numbering mode to hardware numbering BOARD
    GPIO.setmode(GPIO.BOARD)
    GPIO.setup(led_pin, GPIO.OUT)  # LED pin set as output
    GPIO.setup(but_pin, GPIO.IN)  # button pin set as input

    # Initial state for LEDs:
    GPIO.output(led_pin, GPIO.LOW)

    print("Starting demo now! Press CTRL+C to exit")
    try:
        while True:
            print("Waiting for button event")
            GPIO.wait_for_edge(but_pin, GPIO.FALLING)

            # event received when button pressed
            print("Button Pressed!")
            GPIO.output(led_pin, GPIO.HIGH)
            time.sleep(1)
            GPIO.output(led_pin, GPIO.LOW)
    finally:
        GPIO.cleanup()  # cleanup all GPIOs


if __name__ == '__main__':
    signal.signal(signal.SIGINT, signal_handler)
    main()

```

- GPIO is set to input mode, the GPIO interrupt function is enabled, and it responds to rising/falling edge events of the pin. Test code `button_interrupt.py`. This example implements:
  - Controls `40PIN_GPIO2_3V3` (pin 15) to pull high and low with a 4s period and a 50% duty cycle, i.e., high for 2s then low for 2s, running continuously while the program runs;
  - Detects the falling edge of `SPI0_CS0_3V3` (pin 24) to trigger an interrupt; the interrupt handler controls `40PIN_GPIO6_3V3` (pin 16) to toggle high/low rapidly 5 times. As long as the user pulls `SPI0_CS0_3V3` low, they can see `40PIN_GPIO6_3V3` toggle with a 1s period and a 50% duty cycle, i.e., 0.5s high and 0.5s low, running for 5 cycles in total.

```python
#!/usr/bin/env python3
import sys
import signal
import Hobot.GPIO as GPIO
import time


def signal_handler(signal, frame):
    sys.exit(0)


# Define the GPIO channels in use:
# 15 as output, can light up an LED
# 16 as output, can light up an LED
# but_pin as input, can connect to a button
led_pin_1 = 15  # BOARD numbering 15
led_pin_2 = 16  # BOARD numbering 16

# Disable warning messages
GPIO.setwarnings(False)


def determine_pins():
    board_id = GPIO.gpio_pin_data.parse_boardid()
    if GPIO.gpio_pin_data.if_s100_40pin(board_id):
        return 24
    else:
        return 27


# When the button is pressed, LED 2 blinks quickly 5 times
def blink(channel):
    print("Blink LED 2")
    for i in range(5):
        GPIO.output(led_pin_2, GPIO.HIGH)
        time.sleep(0.5)
        GPIO.output(led_pin_2, GPIO.LOW)
        time.sleep(0.5)


def main():
    but_pin = determine_pins()
    # Pin Setup:
    GPIO.setmode(GPIO.BOARD)  # BOARD pin-numbering scheme
    GPIO.setup([led_pin_1, led_pin_2], GPIO.OUT)  # LED pins set as output
    GPIO.setup(but_pin, GPIO.IN)  # button pin set as input

    # Initial state for LEDs:
    GPIO.output(led_pin_1, GPIO.LOW)
    GPIO.output(led_pin_2, GPIO.LOW)

    # Register blink as the interrupt handler for the button falling-edge event
    GPIO.add_event_detect(but_pin, GPIO.FALLING, callback=blink, bouncetime=10)
    # Start test; Led1 blinks slowly
    print("Starting demo now! Press CTRL+C to exit")
    try:
        while True:
            # blink LED 1 slowly
            GPIO.output(led_pin_1, GPIO.HIGH)
            time.sleep(2)
            GPIO.output(led_pin_1, GPIO.LOW)
            time.sleep(2)
    finally:
        GPIO.cleanup()  # cleanup all GPIOs


if __name__ == '__main__':
    signal.signal(signal.SIGINT, signal_handler)
    main()

```
## hb_gpioinfo Tool Introduction

hb_gpioinfo is a GPIO helper tool adapted for the RDK S100. It can show the correspondence between PinName and PinNum of the current development board. Example command output is as follows:
```shell
sunrise@ubuntu:/root$ sudo hb_gpioinfo
|--- ---------------- --------------------|
|Idx|        Pin Name|            Pin Func|
|--- ---------------- --------------------|
|439|        GNSS_INT|                gpio|
|--- ---------------- --------------------|
|440|       PERI_RSTO|      Not Configured|
|--- ---------------- --------------------|
|441|        CAM_PINT|      Not Configured|
|--- ---------------- --------------------|
|442|          SD_1V8|        video_sd_1v8|
|--- ---------------- --------------------|
|443|      SD_BUS_POW|      Not Configured|
|--- ---------------- --------------------|
|444|     SENSOR0_ERR|      Not Configured|
|--- ---------------- --------------------|
|445|     SENSOR1_ERR|      Not Configured|
|--- ---------------- --------------------|
|446|     SENSOR2_ERR|      Not Configured|
|--- ---------------- --------------------|
|447|     SENSOR3_ERR|      Not Configured|
|--- ---------------- --------------------|
|448|     SENSOR4_ERR|      Not Configured|
|--- ---------------- --------------------|
|449|     SENSOR5_ERR|      Not Configured|
|--- ---------------- --------------------|
|450|     SENSOR6_ERR|      Not Configured|
|--- ---------------- --------------------|
|451|     SENSOR7_ERR|      Not Configured|
|--- ---------------- --------------------|
|452|     SENSOR8_ERR|      Not Configured|
|--- ---------------- --------------------|
|453|     SENSOR9_ERR|                gpio|
|--- ---------------- --------------------|
|454|    SENSOR10_ERR|      Not Configured|
|--- ---------------- --------------------|
|455|    SENSOR11_ERR|      Not Configured|
|--- ---------------- --------------------|
|456|     LPWM0_DOUT0|     cam_lpwm0_dout0|
|--- ---------------- --------------------|
|457|     LPWM0_DOUT1|     cam_lpwm0_dout1|
|--- ---------------- --------------------|
|458|     LPWM0_DOUT2|     cam_lpwm0_dout2|
|--- ---------------- --------------------|
|459|     LPWM0_DOUT3|     cam_lpwm0_dout3|
|--- ---------------- --------------------|
|460|     LPWM1_DOUT0|     cam_lpwm1_dout0|
|--- ---------------- --------------------|
|461|     LPWM1_DOUT1|     cam_lpwm1_dout1|
|--- ---------------- --------------------|
|462|     LPWM1_DOUT2|     cam_lpwm1_dout2|
|--- ---------------- --------------------|
|463|     LPWM1_DOUT3|     cam_lpwm1_dout3|
|--- ---------------- --------------------|
|464|        I2C0_SCL|        cam_i2c0_scl|
|--- ---------------- --------------------|
|465|        I2C0_SDA|        cam_i2c0_sda|
|--- ---------------- --------------------|
|466|        I2C1_SCL|        cam_i2c1_scl|
|--- ---------------- --------------------|
|467|        I2C1_SDA|        cam_i2c1_sda|
|--- ---------------- --------------------|
|468|        I2C2_SCL|        cam_i2c2_scl|
|--- ---------------- --------------------|
|469|        I2C2_SDA|        cam_i2c2_sda|
|--- ---------------- --------------------|
|470|        I2C3_SCL|        cam_i2c3_scl|
|--- ---------------- --------------------|
|471|        I2C3_SDA|        cam_i2c3_sda|
|--- ---------------- --------------------|
|472|        I2C4_SCL|        cam_i2c4_scl|
|--- ---------------- --------------------|
|473|        I2C4_SDA|        cam_i2c4_sda|
|--- ---------------- --------------------|
|474|       UART1_RXD|      peri_uart1_rxd|
|--- ---------------- --------------------|
|475|       PCM0_MCLK|      Not Configured|
|--- ---------------- --------------------|
|476|       PCM0_BCLK|      Not Configured|
|--- ---------------- --------------------|
|477|      PCM0_FSYNC|      Not Configured|
|--- ---------------- --------------------|
|478|      PCM0_DATA0|      Not Configured|
|--- ---------------- --------------------|
|479|      PCM0_DATA1|      Not Configured|
|--- ---------------- --------------------|
|480|   EMAC_MDC_HSI0|  peri_emac_mdc_hsi0|
|--- ---------------- --------------------|
|481|  EMAC_MDIO_HSI0| peri_emac_mdio_hsi0|
|--- ---------------- --------------------|
|482|          SD_CLK|      Not Configured|
|--- ---------------- --------------------|
|483|          SD_CMD|      Not Configured|
|--- ---------------- --------------------|
|484|        SD_DATA0|      Not Configured|
|--- ---------------- --------------------|
|485|        SD_DATA1|      Not Configured|
|--- ---------------- --------------------|
|486|        SD_DATA2|      Not Configured|
|--- ---------------- --------------------|
|487|        SD_DATA3|      Not Configured|
|--- ---------------- --------------------|
|488|        SD_DATA4|      Not Configured|
|--- ---------------- --------------------|
|489|        SD_DATA5|      Not Configured|
|--- ---------------- --------------------|
|490|        SD_DATA6|      Not Configured|
|--- ---------------- --------------------|
|491|        SD_DATA7|      Not Configured|
|--- ---------------- --------------------|
|492|    SD_DATA_STRB|      Not Configured|
|--- ---------------- --------------------|
|493|        SD_DET_N|      Not Configured|
|--- ---------------- --------------------|
|494|        SD_WPROT|      Not Configured|
|--- ---------------- --------------------|
|495|        I2C5_SCL|       peri_i2c5_scl|
|--- ---------------- --------------------|
|496|        I2C5_SDA|       peri_i2c5_sda|
|--- ---------------- --------------------|
|497|       SPI0_CSN0|      peri_spi0_csn0|
|--- ---------------- --------------------|
|498|       SPI0_CSN1|      peri_spi0_csn1|
|--- ---------------- --------------------|
|499|       SPI0_MOSI|      peri_spi0_mosi|
|--- ---------------- --------------------|
|500|       SPI0_MISO|      peri_spi0_miso|
|--- ---------------- --------------------|
|501|       SPI0_SCLK|      peri_spi0_sclk|
|--- ---------------- --------------------|
|502|       SPI1_CSN0|      peri_spi1_csn0|
|--- ---------------- --------------------|
|503|       SPI1_CSN1|      peri_spi1_csn1|
|--- ---------------- --------------------|
|504|       SPI1_MOSI|      peri_spi1_mosi|
|--- ---------------- --------------------|
|505|       SPI1_MISO|      peri_spi1_miso|
|--- ---------------- --------------------|
|506|       SPI1_SCLK|      peri_spi1_sclk|
|--- ---------------- --------------------|
|507|       UART0_TXD|      peri_uart0_txd|
|--- ---------------- --------------------|
|508|       UART0_RXD|      peri_uart0_rxd|
|--- ---------------- --------------------|
|509|      UART0_RTSN|     peri_uart0_rtsn|
|--- ---------------- --------------------|
|510|      UART0_CTSN|     peri_uart0_ctsn|
|--- ---------------- --------------------|
|511|       UART1_TXD|      peri_uart1_txd|
|--- ---------------- --------------------|
|--- ---------------- --------------------|
```

## FAQ

### Running the GPIO example produces no output

**Cause**: Some examples (such as `simple_out.py`) produce no output themselves and only toggle the output pin level. Other examples (such as `simple_input.py` and `button_led.py`) print only when the input level changes, and produce no output when the level is unchanged.

**Solution**: Confirm whether the script produces no output by design; for examples that print only on change, manually toggle the input pin level.

### The pin level does not change with operations

**Cause**: When the input pin is floating, its level is indeterminate and the reading does not change with operations; if no measurement point is connected to the output pin, level changes cannot be observed.

**Solution**: Connect the input pin to a defined level (GND or 3.3V) and do not leave it floating; connect a multimeter or LED to the output pin for observation. The 40-pin digital IOs use **3.3V** levels; when connecting external devices, confirm that the levels match.

### The pin is reported as already occupied

**Cause**: The GPIO is already used by another process.

**Solution**: Terminate the occupying process and retry; the examples automatically call `GPIO.cleanup()` on exit to release the pins. You can also use `GPIO.setwarnings(False)` to suppress warnings.
