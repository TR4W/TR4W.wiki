# HamLib Rig Control

## Overview

[HamLib](https://hamlib.github.io/) is an open-source radio control library that supports over 200 different radio types through a single unified API. TR4W integrated HamLib support in v4.125 (2023), allowing TR4W to automatically control many radios that TR4W may not support directly — including older radios, newer SDR radios, and models such as the Expert Interface TCI, Yaesu FT-757GXII, Ten-Tec Omni, and Flex SDR over a network connection.

HamLib is now statically linked as DLL library files inside TR4W. There is no longer any need to run rigctld as a separate process for most users. Simply checking a box in the radio configuration dialog is all that is required.

## Quick Setup

For the majority of users, setup requires only a few steps:

1. Open the Radio 1 configuration dialog with **Shift+Ctrl+5**.
2. Select your radio's make and model from the dropdown list. If your specific radio is not listed, select **HamLib-Any**.
3. Check the **Use HamLib** checkbox.
4. Click **OK**.

TR4W will now use HamLib for all radio control on Radio 1. The COM port and baud rate settings already configured in the radio dialog are passed directly to HamLib — no additional serial port configuration is needed.

## Configuration Statements

These parameters can be set in `tr4w.ini` (opened via **Ctrl+J**) or directly in the configuration file.

### RADIO ONE USE HAMLIB

**Default:** `FALSE`

This tells TR4W to use the Hamlib library for rig control. Even if the radio is normally used directly by TR4W, this exclusively uses HamLib for all radio control.

This is the primary switch for HamLib support. Enabling this in the radio dialog (by checking "Use HamLib") sets this parameter to `TRUE`.

### RADIO TWO USE HAMLIB

**Default:** `FALSE`

Follows the same pattern as `RADIO ONE USE HAMLIB`. When running in two-radio mode, set this to `TRUE` to use HamLib for Radio 2. Configure Radio 2 via the equivalent radio dialog (Shift+Ctrl+6).

### RADIO ONE HAMLIB ID

**Default:** `NONE`

Each different radio that HamLib controls has a unique ID. In the case where HamLib has added a new radio before TR4W has added it to the radio drop-down, this allows (using the tr4w.ini file) to set the radio ID for HamLib. Just select HamLib-Any in the radio drop-down, check the box for HamLib control and set the HAMLIB ID to the HamLib ID (obtained by entering `rigctld -i`) and you can talk to that radio type.

Only set this parameter when using **HamLib-Any** as the radio type. Leave it at `NONE` when selecting a specific radio from the dropdown.

### HAMLIB PATH

**Default:** `NONE`

This is the location of the HamLib rigctld executable and its associated DLL (`libhamlib-4.dll`).

This is only required when running in **rigctld mode** (legacy). Leave at `NONE` when using the default Direct DLL mode.

### HAMLIB RIGCTLD IP ADDRESS

**Default:** `127.0.0.1`

TR4W connects to rigctld via a TCP/IP socket. This is the IP address of the computer where rigctld is running. This will normally always be `127.0.0.1` but the option is here for special cases where the hamlib is running on a different computer.

This parameter applies to **rigctld mode only**. Not used in Direct DLL mode.

### HAMLIB RIGCTLD PORT

**Default:** `4532`

TR4W connects to rigctld via a TCP/IP socket. This is the socket that rigctld listens on for connections. The default in rigctld is 4532.

This parameter applies to **rigctld mode only**. Not used in Direct DLL mode.

### HAMLIB RIGCTLD RUN AT STARTUP

**Default:** `TRUE`

This tells TR4W to launch the rigctld process when TR4W starts up and to shut it down when TR4W closes. In some cases, one may want to use rigctld that was started previously. This should always be `TRUE` unless you have a very specific case and are well aware of what you are doing.

This parameter applies to **rigctld mode only**.

## HamLib Direct DLL vs rigctld

TR4W supports two modes of HamLib operation:

### Direct DLL (recommended)

HamLib is statically linked inside TR4W as a DLL. When you check "Use HamLib" in the radio dialog, TR4W communicates with your radio directly through this built-in library. No external processes are required.

- **How to enable:** Check "Use HamLib" in the radio setup dialog (Shift+Ctrl+5).
- **COM port/baud:** Uses whatever serial port settings are already configured in the radio dialog.
- **HAMLIB PATH:** Leave as `NONE`.
- **Recommended for:** All new setups.

### rigctld Daemon (legacy)

In earlier versions of TR4W's HamLib integration, TR4W communicated with a separately running `rigctld` process via TCP/IP on localhost port 4532. This mode still works and may be useful for advanced configurations (such as running rigctld on a different computer on the network).

- **How to enable:** Set `HAMLIB PATH` to the directory containing `rigctld.exe` and `libhamlib-4.dll`.
- **Port/address:** Configured with `HAMLIB RIGCTLD PORT` and `HAMLIB RIGCTLD IP ADDRESS`.
- **Startup:** Controlled by `HAMLIB RIGCTLD RUN AT STARTUP`.
- **Recommended for:** Only when you have a specific reason to use a separate rigctld process.

For most users the Direct DLL mode is the right choice — it requires no additional software and is simpler to set up.

## Example: Adding an Unsupported Radio

If your radio model does not appear in the TR4W dropdown but is supported by HamLib, follow these steps:

1. Open the Radio 1 dialog (**Shift+Ctrl+5**).
2. Select **HamLib-Any** from the radio type dropdown.
3. Set the correct COM port and baud rate for your radio.
4. Check the **Use HamLib** checkbox.
5. Click **OK**.
6. Find your radio's HamLib model ID by running `rigctld -i` from a command prompt (this prints a list of all supported rigs and their numeric IDs), or by checking the [HamLib supported radios list](https://hamlib.github.io/).
7. Open `tr4w.ini` (**Ctrl+J**) and set:
   ```
   RADIO ONE HAMLIB ID=<your radio's numeric HamLib ID>
   ```
8. Restart TR4W.

TR4W will now connect to your radio using the specified HamLib driver.

## Notes and Limitations

- **CW by CAT** and **CW Speed Sync** work with HamLib for supported radios. These features send CW and synchronize the internal keyer speed via CAT commands rather than through a hardware keyer port.
- **Split VFO:** Some radios do not support direct VFOB control through HamLib. Yaesu radios in particular have known issues with split operation via HamLib — if split is not working as expected with a Yaesu radio, this is the likely cause.
- **Single radio:** HamLib support is available for both Radio 1 and Radio 2 in two-radio mode.
- **Feedback:** HamLib integration is actively maintained. If you encounter issues with a specific radio, please open an issue on the [TR4W GitHub repository](https://github.com/n4af/TR4W/issues).
- For the list of radios verified to work with CW by CAT and CW Speed Sync, see [[Radios that Support CWByCAT and SpeedSync]].
