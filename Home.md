#D-Link DSP-W215 mydlink Home Smart Plug

###Basic info
The device uses HNAP protocol which is SOAP based protocol [wikipedia](https://en.wikipedia.org/wiki/Home_Network_Administration_Protocol)
List of available actions is available at address http://<device ip address>/HNAP1

###Request authorization
HNAP action requests must be authenticated and contain these HTTP headers:<br>
* SOAPAction - SOAP action name with full namespace (e.g. http://purenetworks.com/HNAP1/GetDeviceSettings)
* HNAP_AUTH - authentication information
* Cookie - authentication cookie