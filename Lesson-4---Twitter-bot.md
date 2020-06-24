**Lesson 4**: Involved multiple layers of setup and configuration between the Arduino, Raspberry Pi, Twitter Dev tools, and Python packages. First was setting up the Raspberry Pi by installing and configuring the Operating System. This was followed setting up a test case with on the Arduino with an LED. After all necessary packages were installed we created test script for the Arduino to pass string information and the Raspberry Pi to read it in, upon verifying the text the LED was set to blink. Instructions for setting up a development application through Twitter was followed. After successfully creating our Twitter API, we began our project. I decided to use a temperature sensor and provide that reading into the Raspberry Pi. On the Pi I configured the camera to take a photo of the Arduino and Sensor setup. My python script was written pull information from serial and create a string status from it, when then took a picture and stored it on the Raspberry Pi. Finally I used the status generated from the Arduino and photo taken from the Pi to upload a media status into Twitter.  

**Components used:**
* Arduino Uno R3
* Breadboard
* DHT11 Temperature Sensor
* Raspberry Pi
* Pi Camera 
* Twitter API

**Screenshot of Arduino Code**

<a href="https://imgur.com/JDpKjKa"><img src="https://i.imgur.com/JDpKjKa.png" title="source: imgur.com" /></a>

**Screenshot of Python Code**

<a href="https://imgur.com/cGMFbfI"><img src="https://i.imgur.com/cGMFbfI.png" title="source: imgur.com" /></a>

**Screenshot 2 of Arduino & Sensor**

<a href="https://imgur.com/c3CQeWw"><img src="https://i.imgur.com/c3CQeWw.jpg" title="source: imgur.com" /></a>

[Link to Youtube Video](https://youtu.be/SFrmURoqcC8)

**Things Learned**

Lesson 4 had a lot of different steps and many of them if missed or done incorrectly would keep you from moving forward. I learned how to use SSH to communicate and transfer files to the Raspberry Pi. I also learned how to read data from serial into a python script. I enjoying learning about how to use the Raspberry Pi camera as there are many applications for this. After going through the Twitter bot tutorial I was able to research the various functions that Twython had to offer to gain additional insights on capabilities when having access to a platform API. 
