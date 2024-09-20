# Introduction
This page lists all error codes that might just happen and are shown on the HAL9000s display (and in the log files of the services). The error numbers are 3-digits and each digit has a contextual meaning (just read on...). The individual error descriptions and guidance for resolving the error are documented in the wiki of the language-resource repository (currently [`HAL9000-demo-en_US`](https://github.com/juergenpabel/HAL9000-demo-en_US/wiki) and [`HAL9000-demo-de_DE`](https://github.com/juergenpabel/HAL9000-demo-de_DE/wiki) are provided).

## Numbering scheme
The numbering scheme is laid out such that:
* the first digit (**X**xx) represents the service component
* the second digit (x**X**x) represents a subsystem within the service component
* the third digit (xx**X**) represents a specific error scenario

The following sections list all the error-codes per service component (first digit), these are:
* **1**xx = Service brain
* **2**xx = Service frontend
* **3**xx = Service kalliope
* **4**xx = Service console
And than there is one more top-level (first digit) error-code category: software bugs (known or unknown - but sometimes expectable):
* **9**xx = Software bugs

# Error-codes: Service brain
* **100** = daemon not started (podman container "hal9000-brain" not running?)  
* **11**x = plugin brain  
**TODO**
* **12**x = plugin frontend  
**TODO**
* **13**x = plugin kalliope  
**TODO**
* **14**x = plugin mqtt  
**TODO**
* **15**x = plugin enclosure  
**TODO**
* **16**x = plugin script  
**TODO**

# Error-codes: Service frontend
* **200** = daemon not started (podman container "hal9000-frontend" not running?)
* **21**x = frontend "arduino"
  * **210** = Serial communications: No connection to host (the arduino perceives the serial link to be dead; most likely the service 'frontend' isn't running or it can't access `/dev/ttyHAL9000`)
  * **211** = Board initialization (this really shouldn't happen with the supported boards, but who knows...)
  * **212** = LittleFS filesystem error (filesystem mount issue or some other issue; most likely due to a bug in the firmware or some littlefs filesystem corruption)
  * **213** = Board configuration (JSON syntax or data error, like I2C configuration missing/wrong, ...)
  * **214** = Application configuration (JSON syntax or data error; most likely due to a bug in the firmware or some littlefs filesystem corruption)
  * **215** = Application settings load/save error (INI syntax error; most likely due to a bug in the firmware when saving settings or in the service frontend by sending invalid configuration data)
  * **216** = Serial communications: missing/invalid key/value (probably an error in the service 'frontend')
  * **217** = GUI screen/animations: (JSON syntax or data error)
  * **218** = I2C issue talking to the MCP23x17
  * **219** = Application runtime error: could be anything - but for sure it's a BUG, please open a github issue
* **22**x = frontend "flet"  
**TODO**

# Error-codes: Service kalliope
* **300** = daemon not started (podman container "hal9000-kalliope" not running?)
* **31**x = module wake-word  
**TODO**
* **32**x = module Speech-to-Text (STT)  
**TODO**
* **33**x = module skill  
**TODO**
* **34**x = module Text-to-Speech (TTS)  
**TODO**

# Error-codes: Service console
* **400** = daemon not started (podman container "hal9000-console" not running?)  
**TODO**

# Error-codes: Software bugs
* **911** = service component brain: a plugin did not implement `runlevel_error()`
* **921** = service component frontend: frontend 'flet' doesn't show (gui) screen 'animations'
* **922** = service component frontend: frontend 'flet' doesn't implement a requested screen functionality
* **923** = service component frontend: frontend 'flet' doesn't implement a requested overlay functionality
* **924** = service component frontend: frontend 'flet' doesn't implement a requested command  
**TODO**
