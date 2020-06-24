**Lesson 4**: Involved multiple layers of setup and configuration between the Arduino, Raspberry Pi, Twitter Dev tools, and Python packages. First was setting up the Raspberry Pi by installing and configuring the Operating System. This was followed setting up a test case with on the Arduino with an LED. After all necessary packages were installed we created test script for the Arduino to pass string information and the Raspberry Pi to read it in, upon verifying the text the LED was set to blink. Instructions for setting up a development application through Twitter was followed. After successfully creating our Twitter API, we began our project. I decided to use a temperature sensor and provide that reading into the Raspberry Pi. On the Pi I configured the camera to take a photo of the Arduino and Sensor setup. My python script was written pull information from serial and create a string status from it, when then took a picture and stored it on the Raspberry Pi. Finally I used the status generated from the Arduino and photo taken from the Pi to upload a media status into Twitter.  

**Components used:**
* Arduino Uno R3
* Breadboard
* DHT11 Temperature Sensor
* Raspberry Pi
* Pi Camera 
* Twitter API

**Screenshot of Arduino Code**

<blockquote class="imgur-embed-pub" lang="en" data-id="a/QRNylBs"><a href="//imgur.com/a/QRNylBs"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

**Screenshot 1 of Thingspeak Graph**

<a href="https://imgur.com/bPvdw4G"><img src="https://i.imgur.com/bPvdw4G.png" title="source: imgur.com" /></a>

**Screenshot 2 of Thingspeak Graph**

<a href="https://imgur.com/ptWXOiM"><img src="https://i.imgur.com/ptWXOiM.png" title="source: imgur.com" /></a>

[Link to Youtube Video](https://youtu.be/SFrmURoqcC8)

**Things Learned**

Lesson 3 required a good amount of problem solving in order to combine previously learned information related to sensors and combining them together. I was fortunate to find good material involving the ESP-01 and was able to utilize Thingspeak. This helped me learn how to send data to a web server using an API key. I was able to appropriately duplicate the send message functions to display all 8 readings on Thingspeak, creating a nice display of change over time.
