# Installation
Standard installation. Plus...
## Configure lighttpd
* **Install:** `sudo apt-get install lighttpd`
* **Disable upstart job:** `sudo update-rc.d -f lighttpd remove`
* **Link config:** `sudo ln $(rospack find contextual_interfaces)/conf/lighttpd.conf /etc/lighttpd`
* **Create log dir:** `mkdir $(rospack find contextual_interfaces)/lighttpd`