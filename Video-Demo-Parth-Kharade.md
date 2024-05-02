This page provides an overview of my (Parth's) contribution to the final project for the course ECEN-5713 in the Spring 24 semester. The page also gives a brief outline of the challenges faced and learning outcomes of the project.

# Demo Video Outline

* Project Statement and Division of Work
* System Overview
* Approach and Explanation of Code written.
* Functional Demo.
* [Link to Video.](https://drive.google.com/file/d/1lO4_TK8IJl1dublcPhqdAnHH-vF7KVbO/view?usp=sharing)

# Challenges Faced

* I had trouble getting the WiFi auto-connect to to work with my RaspberryPi. I noticed that the brcmfmac driver was not getting loaded despite the correct startup scripts in /etc/init.d. Changing Buildroot to 2024.04 from 2022.04 seemed to solve this problem but I am yet to determine the root cause.

* The web API interface was an entirely new thing for me. Understanding how authorization workflows and access tokens work and then using this knowledge to write functional scripts was fun and challenging.

* I always tested scripts on my host machine first before running them on an RPi. However this had it's own pitfall. My host machine usually had all the dependencies required for a command to execute already setup. For example curl requires openssl to be installed to issue requests to https servers. This had to be enabled separately in the Buildroot configuration.

* For some reason curl POST requests don't work when issue them from my RaspberryPi. I am yet to figure out what is causing this issue.

# Major Learnings

* Understood the boot-up flow and custom image build process for an actual piece of hardware.

* Using Linux utilities(cURL and jQuery) to fetch and parse data from Web API servers.

* Using Linux utilities (netcat) to implement simple socket connections.

* Understanding how to issue API requests to web servers using access tokens.
