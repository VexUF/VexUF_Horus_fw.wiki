This guide provides an overview of all available commands in the _VexUF:Horus_ CLI, including usage examples and explanations.
For the [[CLI: Command Line Interface - Technical aspects]], please follow the link. 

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
_VexUF:Horus_ has three [[AVs (Analog voltage sensors)]] (named AV 1, AV2, and AV3), that when enabled, check the voltage of the power source connected to them (in a range of 0 to 30V). The read voltage can trigger a number of [[Triggers]], and can also set the status of the [[Indicators]] for such AV.

- **Get the status of the AVs**:
  
  Use the command `AV` to get the status of all AVs. Or specify an AV number using `AV <n>` for detailed information about a given AV sensor.
  ```sh
  VexUF:Horus> av 
  AV1 is enabled, AV2 is enabled, AV3 is enabled.
  Provide an AV number (like `AV 1`) for more details.

  Ok!
  VexUF:Horus> av 1 
  AV1 is enabled with the following rules:
    Slow Rule Enabled. Min: 1, Max: 1000
    Fast Rule Enabled. Min: 0, Max: 0
    On Rule Enabled. Min: 0, Max: 0

  OK!
  VexUF:Horus>
  ```

- **AV Indicator rules**
  
  Each of the AVs has three rules that can be turned on or off. The rules are:
  - SLOW: when the read voltage of the AV is between the rules `min` and `max` values, the indicator for such AV will be blinking slowly (once every second).
  - FAST: when the read voltage of the AV is between the rules `min` and `max` values, the indicator for such AV will be blinking rapidly (once every tenth of a second).
  - On: when the read voltage of the AV is between the rules `min` and `max` values, the indicator for such AV will be held on.

  To enable a rule use the command `AV <n> <rule> <enable|disable>`. To set the range of a rule (once enabled), use the command `AV <n> <rule> <min> <max>`. Where as `<n>` is the AV number `1`, `2`, or `3`; `<rule>` is the rule name `SLOW`, `FAST`, or `ON`, and `<min>` and `<max>` are the minimum, and maximum values to trigger this rule.

  ```sh
    VexUF:Horus> av 
  AV1 is enabled, AV2 is disabled, AV3 is enabled.
  Provide an AV number (like `AV 1`) for more details.

  Ok!
  VexUF:Horus> av 2 enable 
  AV2 is set to enabled.

  Ok!
  VexUF:Horus> av 2 
  AV2 is enabled with the following rules:
    Slow rule Disabled.
    Fast rule Disabled.
    On rule Disabled.

  Ok!
  VexUF:Horus> av 2 slow enable 
  AV2 SLOW rule enabled.

  Ok!
  VexUF:Horus> av 2 slow 1000 2000 
  AV2 SLOW rule set to Min: 1000, Max: 2000

  Ok!
  VexUF:Horus> av 2 fast enable 
  AV2 FAST rule enabled.

  Ok!
  VexUF:Horus> av 2 fast 2001 3000 
  AV2 FAST rule set to Min: 2001, Max: 3000

  Ok!
  VexUF:Horus> av 2
  AV2 is enabled with the following rules:
    Slow Rule Enabled. Min: 1000, Max: 2000
    Fast Rule Enabled. Min: 2001, Max: 3000
    On Rule Disabled.

  Ok!
  VexUF:Horus>
  ```

### TNC (Terminal Node Controller):
_VexUF:Horus_ comes equipped with a serial interface to connect directly to a [[TNC (Terminal Node Controller)]] for use with communications between EOCs or Amateur Radio operators that can send a message to a remote station automatically when any of the [[Triggers]] is triggered, or on specific time alarms.

- **Enabling or Disabling the TNC**:
  
  To enable or disable the TNC module, use the commands `TNC <enable|disable>`. You can also use `TNC` to get the status of the TNC.
  ```sh
  VexUF:Horus> tnc 
  TNC is currently enabled, with the following configuration
    Callsign  : AL0Y
    Baud Rate : 9600

  Ok!
  VexUF:Horus> tnc disable 
  TNC disabled

  Ok!
  VexUF:Horus> tnc enable  
  TNC enabled

  Ok!
  VexUF:Horus>
  ```

- **Baud Rate**:
  
  To get the current Baud rate for the serial communication between VexUF:Horus and the TNC, use the command `TNC baud`. You can also use `TNC baud <baud_rate>` to set the new Baud rate.
  _note_: Setting the baud rate takes effect immediately. Check your TNC's manual if you need to reset it as well.
  _note_: Allowed Baud rates are: Allowed rates are: 300, 600, 1200, 4800, 9600, 19200, 57600, or 115200.
  ```sh
  VexUF:Horus> tnc baud 
  Current Baud Rate: 115200

  Ok!
  VexUF:Horus> tnc baud 9600 
  Baud rate set to: 9600

  Ok!
  VexUF:Horus> tnc baud 100  
  Invalid baud rate.
  Allowed rates are: 300, 600, 1200, 4800, 9600, 19200, 57600, or 115200.

  No!
  VexUF:Horus>
  ```

- **TNC Messages**:
  
  You can store up to 10 messages that the TNC module can send automatically when triggered. Each message can hold up to 64 characters. You can use those to convey a specific message based on a. given event.

  To get a message, use the command `TNC message <n>` where <n> is the message number (a number between `0` and `9`). You can also use the command `TNC message <n> <message body>` to set a message.
  ```sh
  VexUF:Horus> tnc message 0                                                              
  Message 0: temperature at location xyz is higher than the 75f threshold

  Ok!
  VexUF:Horus> tnc message 1  
  Message 1: av1 voltage dropped below 12v.

  Ok!
  VexUF:Horus> tnc message 2 SD Card is full 
  Message 2 set to: sd card is full

  Ok!
  VexUF:Horus>
  ```

- **TNC Messages**:
  
  You can also store up to 5 paths for the TNC to send the message through. Each path can hold up to 32 characters.

  To get a message, use the command `TNC path <n>` where <n> is the path number (a number between `0` and `4`). You can also use the command `TNC path <n> <path body>` to set a path.
  ```sh
  VexUF:Horus> tnc path 0 
  Path 0: W2TTT

  Ok!
  VexUF:Horus> tnc path 1 
  Path 1: NJ2PC v N3UXK

  Ok!
  VexUF:Horus> tnc path 2 KD2MDV v W2TTT 
  Path 2 set to: KD2MDV v W2TTT

  Ok!
  VexUF:Horus> 
  ```

### PWM (Pulse Width Modulation)
_VexUF:Horus_ also comes with a [[PWM (Pulse Width Modulation)]] module that can control up to 2 lines.

- **Get the PWM Status**:

  To get the status of the PWM module, use the `PWM` command
  ```sh
  VexUF:Horus> pwm 
  PWM1: Enabled - Default value: 800 (80.0% Duty cycle).
  PWM2: Enabled - Default value: 0 (00.0% Duty Cycle).

  Ok!
  VexUF:Horus>
  ```

- **Enable or Disable a PWM**:
  
  To enable or disable a PWM line use the command `PWM <n> <enable|disable>` where `<n>` is the line number (`1`, or `2`).
  ```sh
  VexUF:Horus> pwm 1 enable 
  PWM1 is set to Enabled

  Ok!
  VexUF:Horus> pwm 2 disable 
  PWM2 is set to Disabled

  Ok!
  VexUF:Horus>
  ```

- **Set the default value**:
  Set the default value (duty cycle) for the PWM using the command `PWM <n> value <duty_cycle>` where as `<n>` is the PWM line number, and the `<duty_cycle>` is a number between `0` and `1000` representing the duty cycle.
  ```sh
  VexUF:Horus> pwm 1 value 400 
  PWM1 default value set to: 400

  Ok!
  VexUF:Horus> pwm 2 value 500 
  Error: PWM2 is disabled.

  No!
  VexUF:Horus>
  ```
_note_: The default value is what the PWM initializes to when VexUF:Horus starts up, or resets. however, this changes once a new value to set using one of the [[Triggers]].

### Saving the configurations
To save the current configurations to the on-board memory and persist it after a restart of _VexUF:Horus_, use the command `Save`

- **Saving
  ```sh
  VexUF:Horus> save 
  Configuration saved.

  Ok!
  VexUF:Horus>
  ```

### Help
  You can access the help for _VexUF:Horus_ at any moment using the command `Help` or `Help <command>`
  ```sh
  VexUF:Horus> help 
  Available commands:
    - info
    - time
    - temperature
    - buzzer
    - av
    - tnc
    - pwm
    - save
    - help
  Use 'help <command>' for more information.

  Ok!
  VexUF:Horus> help av 
  Help for 'av':
  AV: Manage AV peripherals.
    - Use 'AV' to show statuses of all AVs.
    - Use 'AV <n>' where <n> is 1, 2, or 3 to get details about a specific AV.
    - Use 'AV <n> <enable|disable>' to enable or disable a specific AV.
    - Use 'AV <n> <slow|fast|on> <enable|disable>' to control LED blinking rules.
    - Use 'AV <n> <slow|fast|on> <min> <max>' to set min and max values for blinking rules.

  Ok!
  VexUF:Horus>
  ```

### Command status:
The CLI in _VexUF:Horus_ always returns a status of `OK!` or `NO!` after running any command. This is to convey whether a command has been successfully executed or not. 

This can be useful when automatizing the communication with _VexUF:Horus using a software on a computer and the software needs to know if the command was successful or not.