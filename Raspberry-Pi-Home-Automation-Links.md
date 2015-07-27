### Some Raspberry Pi Home Automation Links

For using the Pi in conjunction with the Amazon Echo for voice control: [Amazon Echo Hue Bridge](https://github.com/armzilla/amazon-echo-ha-bridge)

To build the above make sure you have maven installed.  Edit src/main/resources/application.properties and put your Pi's IP for upnp.  Then use "mvn spring-boot:run" to compile and run.  Then hit: http://yourpiname.local:8080/configurator.html to configure things.  Tell the Echo to discover devices and the changes will be picked up (if the Pi is on the same network).

An example of modifying the HueMulator.java file to send local heyu commands: [Modified HueMulator.java example to control heyu](https://github.com/swb1701/RaspberryPi/blob/master/homeautomation/HueMulator.java).  Just modify this file in the bridge code and re-run with maven to build and deploy.

Heyu for sending X10 commands from the Pi: 
[http://heyu.tanj.com/](http://heyu.tanj.com/)

Pivot Power Genius for $20: [Walmart Pivot Power Genius](http://www.walmart.com/ip/37425684?wmlspartner=wlpa&adid=22222222227025949859&wl0=&wl1=g&wl2=c&wl3=42969487232&wl4=&wl5=pla&wl6=81461748512&veh=sem)