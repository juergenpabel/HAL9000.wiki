# Error-codes: Numbering scheme
* **0**xx = [System startup](#error-codes--system-startup)
* **1**xx = Service: brain
* **2**xx = Service: frontend
* **3**xx = Service: kalliope
* **4**xx = [Service: console](#error-codes--service-kalliope)

## Error-codes: System startup
**TODO**
* **1**xx = brain daemon
* **2**xx = frontend daemon
* **3**xx = kalliope daemon
* **4**xx = console daemon

## Error-codes: Service brain (**1**xx)
**TODO**
* **10**x = daemon
* **11**x = plugin brain
* **12**x = plugin frontend
* **13**x = plugin kalliope
* **14**x = plugin mqtt
* **15**x = plugin enclosure
* **16**x = plugin script

## Error-codes: Service frontend (**2**xx)
* **20**x = daemon  
**TODO**
* **21**x = frontend "arduino"
  * 211 = Board initialization (currently not used)
  * 212 = LittleFS filesystem error
  * 213 = Board configuration (JSON syntax or data error, like I2C configuration missing/wrong, ...)
  * 214 = Application configuration (JSON syntax or data error; most likely due to a bug in the firmware or some littlefs filesystem corruption)
  * 215 = Application settings load/save error (INI syntax error; most likely due to a bug in the firmware when saving settings or in the service frontend by sending invalid configuration data)
  * 216 = Serial communications: missing/invalid key/value (probably an error in the service 'frontend')
  * 217 = GUI screen/animations: (JSON syntax or data error)
  * 218 = I2C issue talking to the MCP23x17
* **22**x = frontend "flet"  
**TODO**

## Error-codes: Service kalliope
**TODO**
* **30**x = daemon
* **31**x = module wake-word
* **32**x = module stt
* **33**x = module skill
* **34**x = module tts

