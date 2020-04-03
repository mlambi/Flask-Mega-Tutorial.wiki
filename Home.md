Welcome to the FMT wiki!
This is my attempt to learn Python, Flask and Git/GitHub.
I am reading and typing the Flask Mega Tutorial for this project. To learn Python I started with Learn Python The Hard Way. That was a great start, but I have not quite finished it.  Instead, when that turned to creating its first real project, I thought I would take a break from it and try something else.
I have a bunch of Raspberry Pi sitting around. Most are set up with cameras and I use the RPi Cam Web Interface. That has been a good playground for learning about some of the camera stuff, and makes a decent security camera. But I also have several other RPi sitting around, some are equipped with HATs or PHATs.
The project that diverted me was the Pi Zero W with the Pimoroni EnviroPHAT that I have staged in my RV. Through a lot of the winter I have had an SSH terminal open and running the Python script to display all of the values of the different sensors. I thought "wouldn't it be great to have this on a web page instead!"
That led me to wanting to learn Flask.
BTW, the reason I monitor the Pi Zero in the RV is to know if it is connected to shore power.  Shore power here means plugged in to the house AC and keeping the batteries charged.  The inverter is off, so if the extension cord or power fails, the Pi goes down, I lose connectivity, don't see my data, and go and investigate.  That way my batteries are kept full up, and the marine dehumidifier doesn't go cold, and my RV get all moist and muggy and mildewy and ick.

As a follow-on project, I would like to use another Pi Zero with a UnicornPHAT to pull data and provide status via an array of LEDs. A column or two of the LEDs will represent the RV. One with be either Red or Green, and denote that the RV is on-line. Another will change shades to display temperature. Etc.

An API would probably be better, but I think I will try to start with getting visibility via the web, and then using curl or some other such tool to 'screen-scrape'.

Stay tuned.