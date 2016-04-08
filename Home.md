### # # Welcome to the GPSLib wiki!

This wiki is to document the C++ library GPSLib. This library provides the possibility to convert NMEA sentences coming from a GPS device into usage data structure.

**Quality goals:**
* be light (for embedded usage)
* easy to use
* well tested (each class as to have automated tests)
* well documented

**Features:**
* Decode NMEA frames from a string
* Return is frame is incomplete, faulty (missing checksum)
* Give access to NMEA frames data via structure
* Decode stream of NMEA frames
* Create a history of NMEA frames (managing age and frame type
* Give access to a history of NMEA frames
* Configure history size and other aging configuration. 

