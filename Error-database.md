# Error-code structure
* **0**xx = system startup
* **1**xx = service brain
* **2**xx = service frontend
* **3**xx = service kalliope
* **4**xx = service console

# Error-Origin: system startup (0xx)
* **01**x = brain daemon
* **02**x = frontend daemon
* **03**x = kalliope daemon
* **04**x = console daemon

# Error-Origin: brain service (1xx)
* **10**x = daemon
* **11**x = plugin brain
* **12**x = plugin frontend
* **13**x = plugin kalliope
* **14**x = plugin mqtt
* **15**x = plugin enclosure
* **16**x = plugin script

# Error-Origin: frontend service (2xx)
* **20**x = daemon
* **21**x = frontend "arduino"
* **22**x = frontend "flet"


# Error-Origin: kalliope service (3xx)
* **30**x = daemon
* **31**x = module wake-word
* **32**x = module stt
* **33**x = module skill
* **34**x = module tts

