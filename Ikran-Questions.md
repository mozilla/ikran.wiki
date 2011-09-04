##Ikran SIP Questions
---
### Where did the SIP stack come from?
Cisco Systems has open sourced and contributed the code from their enterprise SIP stack to the Ikran project.  

### How is the SIP stack code licensed?
The code is released under the [Mozilla Public License](http://www.mozilla.org/MPL/) 

### SIP is a broad specification with many extensions, will Ikran support all of RFC 3261?
The design goal with Ikran's SIP stack is interoperability.  To best meet the design goal, the Ikran SIP stack will support a subset of the SIP user agent methods.  

Supported SIP Methods:

* INVITE
* REGISTER
* BYE
* ACK
* CANCEL
* UPDATE

More information on SIP can be found within [RFC 3261](http://tools.ietf.org/html/rfc3261) for the UPDATE method, more information can be found in [RFC 3311](http://tools.ietf.org/html/rfc3311).

###What IPPBXs will Ikran inter-operate with? 
* Cisco Unified Communications Manager
* Asterisk PBX
* More coming soon
  
##Ikran Codec Questions
---
###What audio/video codecs will Ikran support?
Ikran will leverage the codecs from the [WebRTC](http://webrtc.org) effort.  This means initially Ikran will support the the iLBC audio codec and the VP8 video codec.  As the IETF web-rtc codec specifications solidify, there will likely be additional audio codec support for: PCMA/PCMA, DTMF telephony tones and signals and Opus.

##Ikran Project Details
----
Some of these questions most likely will be part of the proposed meeting
* Is there any overview documentation describing the project and project milestones? 
* What is the expected timeframe of the project? 




