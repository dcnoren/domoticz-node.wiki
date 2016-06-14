# About
This is a Node.JS project for interfacing with Domoticz, a home automation control panel. This is essentially a replacement UI built for mobile and tablet consumption. It's sole purpose is to build an easy and attractive interface to turn lights, fans, and other switch-based hardware on and off. Has limited support for scenes (work in progress) and security sensors, such as motion and door/window sensors, and finally, support for graphing temperatures.

Utilizes Express for static file serving and API handling, and socket.io for websocket and real-time streaming.

# Requirements
1. Domoticz - get it and install it from https://domoticz.com/
2. MQTT Broker - suggest you try CloudMQTT's free plan: https://www.cloudmqtt.com/plans.html
3. If you wish to use Wit, a voice-processing module, then you need to have a Wit.ai application. The easiest thing to do is clone my Wit.ai application called "Domoticz-wit", available here: https://wit.ai/dcnoren/domoticz-wit

# Quick-start
Setup an MQTT device in Domoticz, but going to your hardware menu and adding a device and entering your MQTT broker information.  

Check your MQTT broker to ensure events are going to the "domoticz/out" topic. On CloudMQTT, you can click the "Websockets UI" button to see this.  

On the server you want to run domoticz-node on:  


	cd /var/www
	git clone https://github.com/dcnoren/domoticz-node.git
	cd domoticz-node/app
	cp default-config.js config.js
	vim config.js

Edit the default config values using the information from your MQTT broker and the Wit.ai client API key for your application. config.security.username and config.security.password are the username/password for basic-auth to protect your dashboard.  

	vim idxMap.js

Edit the idxMap.js file to enter/change any information around the devices that appear on the dashboard. You can find these values by viewing the devices in Domoticz. This is specifically setup to create a de-cluttered dashboard with only the devices you care about. idxMap.scenes.definitions is used to setup scene mappings to Domoticz scenes. You must have scenes defined already in Domoticz. You can find the idx for them in the devices menu, looking for a "scene" device. Define them as:  


	idxMap.scenes.definitions[idx] = "Name You Want";

For example:  


	idxMap.scenes.definitions[1] = "All Off";

Install and run:  


	npm install
	node app.js

To run on a different port:  


	DOMOTICZ_NODE=80 node app.js

Suggest you use pm2 or other node manager to keep everything running

# To-Do
Lots! But, right now, the most urgent thing is making the Wit.ai mappings more easily defined, and maybe finding the names of devices based on pattern-matching, versus requiring manual definitions. These are defined in app.js, I will move them to idxMap.js soon.

# Help!
Please feel free to fork or contact me or file issues/suggestions!