# _VexUF:Horus_ CLI Command Guide

This guide provides an overview of all available commands in the _VexUF:Horus_ CLI, including usage examples and explanations. At the end, a technical section explains how the CLI processes and parses user inputs.

## Command Overview

### Info
Get information about your _VexUF:Horus_. 

- **Get System Information**

  Use the `Info` command to display general information about the _VexUF:Horus_ system.
  ```sh
   VexUF:Horus> info 
   Information: 
     Serial Number       : 92WXJ-LU28F-AJA24-Y82GJ
     VexUF FW Version    : 1.0.2
     VexUF               : C1E9
     Registration Number : XEK-FLP-2S
     Config Status       : Configured
     Config Version      : 2
     Config Count        : 8
   Ok!
   VexUF:Horus> 
   ```

- **Dump memory regions**

  The configurations of _VexUF:Horus_ are saved in an independent that is not re-written by flashing the device's ROM memory or during a firmware update. This memory is split into 5 regions and you can dump the contents of each region for debugging using the command `info dump <n>` where `<n>` is the region number you want to get its contents. 

  ```sh
  VexUF:Horus> info dump 4 
   0270:   6B6A 3468 6670 7A72 7431 736C 6D76 386E 6371 777A 6436 6279 7665 7871 6A6E 756F 
   0280:   6772 796D 7A75 6562 7770 6678 3263 6B68 7361 7037 7876 746C 6771 6D7A 6E73 6100 
   0290:   7674 7032 6371 6B6C 7378 6E75 386D 777A 6A64 7266 7336 6865 6261 7A76 716C 6B70 
   02A0:   7A6E 6F72 6A75 7774 6664 3567 7969 786F 7771 6337 6B66 7068 6376 7A61 6E73 0000
   ....
  Ok!
  VexUF:Horus> 
  ```

### Time
Manage date and time settings.

- **Get Current Date and Time**
  Use `Time` command to get the current date and time
  ```sh
  VexUF:Horus> time 
  Date/Time: 09/03/2024 11:23:24
  Ok!
  VexUF:Horus> 
  ```

- ** Set Current Date and Time**
  Use `Time <YYYY-MM-DD HH:mm:ss>` to set the current time
  ```sh
  VexUF:Horus> time 9/03/2024 11:24:00 
  Date and Time set...
  Ok!
  VexUF:Horus> 
  ```
### Temperature
VexUF:Horus has capabilities to measure the temperature and humidity with an on-board AHT20 Temperature/Humidity sensor, along with any external temperature that is utilizing the I2C bus (if configured). _VexUF:Horus_ also has a temperature sensor for the CPU itself.

You can get the temperature of each of those modules separately, or get all the readings at once

- **Get the temperature readings**

  Use `Temperature ` command to get the temperature and humidity readings:
  ```sh
  VexUF:Horus> temperature 
  Temperature (CPU): 36.01C (96.81F)
  Temperature (Internal): 29.24C (84.64F) - Humidity: 37.91%
  Temperature (External): not configured
  Ok!
  VexUF:Horus> temperature cpu  
  Temperature (CPU): 36.21C (97.18F)
  Ok!
  VexUF:Horus> temperature internal 
  Temperature (Internal): 29.26C (84.67F) - Humidity: 37.87%
  Ok!
  VexUF:Horus> temperature external 
  Temperature (External): not configured
  Ok!
  VexUF:Horus> 
  ```

### Buzzer
VexUF:Horus has an on-board [[Buzzer]] (90db) that can be set to go off in conditions like:
  - On the start up of VexUF:Horus, after running (and passing) all the self-tests.
  - When there is an error
  - When triggered by an alarm or a trigger rule (as configured)

- **Get the buzzer configurations**:

  To get the buzzer configurations, use the `Buzzer` command.
  ```sh
  VexUF:Horus> buzzer              
  Buzzer is Enabled start beep is Disabled. beep on error Enabled.
  Ok!
  VexUF:Horus> 
  ```

-  **Enable or Disable the buzzer** 

  You can use the commands `Buzzer enable` and `Buzzer disable` to enable or disable the buzzer.
  ```sh
  VexUF:Horus> buzzer enable 
  Buzzer Enabled
  Ok!
  VexUF:Horus> buzzer disable 
  Buzzer Disabled
  Ok!
  VexUF:Horus> 
  ```

- **Enable or Disable Start-up beep**:
  
  You can use the commands `buzzer start beep <on|off>` to turn on or off the start up beep when _VexUF:Horus_ starts up, or resets.
  ```sh
  VexUF:Horus> buzzer start beep on 
  Buzzer start beep Enabled
  Ok!
  VexUF:Horus> buzzer start beep off 
  Buzzer start beep Disabled
  Ok!
  VexUF:Horus> 
  ```

- **Enable or Disable Error beep**:
  
  You can use the commands `buzzer error <on|off>` to turn on or off the beep when _VexUF:Horus_ encounters an error.
  ```sh
  VexUF:Horus> buzzer error on 
  Buzzer start beep Enabled
  Ok!
  VexUF:Horus> buzzer error off 
  Buzzer start beep Disabled
  Ok!
  VexUF:Horus> 
  ```

### AV (Analog Voltages)
_VexUF:Horus_ has three [[AVs (Analog voltage sensors)]] (named AV 1, AV2, and AV3), that when enabled, check the voltage of the power source connected to them (in a range of 0 to 30V). The read voltage can trigger a number of [[Triggers]], and can also set the status of the [[Indicators]] for such 