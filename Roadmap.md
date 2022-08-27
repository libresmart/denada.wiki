**What is done?**
* Code + Arduino IDE + 16-key Keypad + ESP32 = Gap buffer demo (main functionality of a text editor)
* Every key press will update the buffer memory, and display it on the serial terminal.
* Simple cursor motion works.
* delete forward/backward works.
* Start typing at new cursor location does what it's supposed to in a gap buffer.

**What is not done?**
* Full keyboard input. (easy)
* Simulated keyboard output. (hard)
* Buffer Switching. (medium)
* Buffer Persistence. (depends on hardware)
* Selection (easy)
* Cut/Copy/Paste (easy, but dependent on multiple buffers, e.g. a hidden paste buffer)

**What else is being considered?**
* SD-Card file load/save to/from buffer
* Bluetooth - unlikely due to power and compatibility
* Backlight - unlikely due to power constraints
* Simulated USB Mass storage (FAT-32, Read Only)
* Local Sync - Runs on host, requites mass storage simulation
* UTF-8

**What is explicitly *not* being considered?**
* Wifi - Power
* Clock/Calendar - Power, Distraction
* Cloud Sync - Distraction, Compatibility

