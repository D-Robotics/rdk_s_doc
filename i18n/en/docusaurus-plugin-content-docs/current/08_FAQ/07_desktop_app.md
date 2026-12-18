---
sidebar_position: 7
title: "Desktop Applications"
description: "Common questions about desktop display, desktop performance, input and language, and application compatibility for third-party applications on the RDK desktop"
---

# Desktop Applications

This section answers common questions about using third-party applications on the RDK desktop, grouped into desktop display, desktop performance, input and language, and application compatibility. It applies to the desktop systems of RDK S100 and RDK S600.

:::info Note
For configuration items related to desktop display, audio, and screen sleep, see [Display Configuration](/System_configuration/display_config), [Audio Configuration](/System_configuration/audio_output), and [Screen Sleep and Power Management](/System_configuration/screen_sleep).
:::

## Desktop Display

### Incorrect Screen Resolution

**Cause**: The HDMI output resolution is not configured according to a mode supported by the monitor.

**Solution**: You can adjust it in Settings → Displays on the desktop, or configure it through Display Options in srpi-config (see [srpi-config Tool Configuration](/System_configuration/srpi_config/overview)).

### No HDMI Display Output

**Cause**: The HDMI cable is not connected properly, the monitor is not powered on or the input source is set incorrectly, or the system has not completed configuration during its first boot.

**Solution**: Troubleshoot in the following order:

1. Confirm that the HDMI cable is connected securely.
2. Confirm that the monitor is powered on and its input source is set to HDMI.
3. Confirm that the power indicator is lit (the system has started).
4. The first system boot takes about 45 seconds for configuration; the desktop should appear after waiting.
5. If there is still no display after a long time (more than 2 minutes), debug through the serial port; see [Debug Serial Port](/System_configuration/debug_serial).

## Desktop Performance

### Desktop Lag

**Cause**: High CPU or BPU usage, too many background services, or heavy desktop effects.

**Solution**:

- Check CPU usage: `top` (see [top command](/Appendix/linux-command-manual/top)).
- Check BPU usage: `hrut_ps` (see [hrut_ps](/Appendix/rdk-command-manual/hrut_ps)).
- Close unnecessary background services.
- Reduce desktop effects: Settings → Appearance → turn off animations.

## Input and Language

### Unable to Log In to Desktop After Switching the System Language

**Cause**: After switching the system language in Settings and restarting the desktop session, the language switch may not complete properly, so you cannot log in even with the correct password.

**Solution**:

1. Open Settings → Region & Language and select the target language.
2. Click restart (only the desktop session restarts, not the device).
3. Enter the password on the lock screen to log in.
4. If you still cannot log in, run `reboot` to restart the device and complete the switch.

:::note Caution
It is recommended not to use the system language switch feature for now. If you need to use it, follow the steps above; if you encounter problems, restart the device.
:::

## Application Compatibility

### VS Code Does Not Open

**Cause**: The Electron shell used by Visual Studio Code may have issues handling GPU hardware acceleration, causing a blank interface or failure to open.

**Solution**: Disable GPU acceleration before starting:

```bash
code --disable-gpu
```

Reference: [Official VS Code FAQ](https://code.visualstudio.com/docs/supporting/faq#_vs-code-is-blank).
