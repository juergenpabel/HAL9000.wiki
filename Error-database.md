# Error-codes: Numbering scheme
* **0**xx = System startup
* **1**xx = Service: brain
* **2**xx = Service: frontend
* **3**xx = Service: kalliope
* **4**xx = Service: console

## System startup (**0**xx)
* **01**x = brain daemon
* **02**x = frontend daemon
* **03**x = kalliope daemon
* **04**x = console daemon

## Service: brain (**1**xx)
* **10**x = daemon
* **11**x = plugin brain
* **12**x = plugin frontend
* **13**x = plugin kalliope
* **14**x = plugin mqtt
* **15**x = plugin enclosure
* **16**x = plugin script

## Service: frontend (**2**xx)
* **20**x = daemon
* **21**x = frontend "arduino"
* **22**x = frontend "flet"


## Service: kalliope (**3**xx)

* **30**x = daemon
* **31**x = module wake-word
* **32**x = module stt
* **33**x = module skill
* **34**x = module tts

