## Getting pySondeHub
pySondeHub can be installed via the pip package manager as follows:

```
pip install sondehub
```

## Initialising the Uploader

Import the Uploader class:
```python
from sondehub.amateur import Uploader
```

Instantiate an Uploader object:
```python
uploader = Uploader("MYCALL")
```

When instantiating, you can also provide uploader position and station information. This is added to the uploaded telemetry packets.
```python
uploader = Uploader(
    "MYCALL",
    uploader_position=[-34.0, 138.0, 100], # [latitude, longitude, altitude]
    uploader_radio="My Radio Information", # Radio information - Optional
    uploader_antenna="My antenna Information" # Antenna information - Optional
)
```

Other optional arguments available when instantiating the uploader are:
```
software_name (str) - Overrides the software name uploaded to Sondehub-Amateur (default: 'pysondehub')
software_version (str) - Overrides the software version uploaded to Sondehub-Amateur (default: Current pysondehub version)
upload_rate (int) - How many seconds between packet uploads. (default: 2),
upload_timeout (int) - Upload timeout, in seconds. (default: 20),
upload_retries (int) - How many times to retry uploading packets. (default: 5)
developer_mode (bool) - Enable Developer mode - If set to True, data uploaded to SondeHub-Amateur is discarded, though any upload errors are still returned.
```
Note that the software_name and software_version information will be displayed on the Sondehub-Amateur tracker on station icons.

## Uploading a Station Location
For a station to appear on the Sondehub-Amateur tracker (as a green dot), 'listener' information needs to be uploaded. To stay on the map, this information should be re-uploaded every ~6 hours.

```python
uploader.upload_station_position(
    "MYCALL",
    [-34.0, 138.0, 100], # [latitude, longitude, altitude]
    uploader_radio="My Radio Information", # Radio information - Optional
    uploader_antenna="My antenna Information" # Antenna information - Optional
)
``` 

## Uploading a Chase-Car Position
Mobile stations can show up on the tracker as a chase-car using the same function, though adding a `mobile=True` argument.
The station callsign will automatically have `_chase` appended when shown on the tracker.
```python
uploader.upload_station_position(
    "MYCALL",
    [-34.0, 138.0, 100], # [latitude, longitude, altitude]
    mobile=True
)
``` 

## Uploading Payload Telemetry
Telemetry can be queued for upload (the time between uploads set by the upload_rate argument of the Uploader constructor) using the `add_telemetry` function.

The callsign you specified in the Uploader constructor will be included with the telemetry, for display on the tracker. If you provided station information in the constructor then that will also be included.

### Bare Minimum example
A basic example of uploading telemetry is as follows:
```python
uploader.add_telemetry(
    "MYBALLOON", # Your payload callsign
    "2022-05-28T00:01:02Z", # Time
    -34.0, # Latitude
    138.0, # Longitude
    10000 # Altitude
)
```

The telemetry packet will be added to a queue for upload on the next upload cycle (every upload_rate seconds).

Note: If both latitude and longitude are set to 0, the packet will be discarded.

### A note on Time
`add_telemetry` can accept time in the following formats:
* A datetime object (e.g. datetime.datetime.utcnow() )
* A string, in any format that python-dateutil's ['parse' function](https://dateutil.readthedocs.io/en/stable/parser.html) can parse. 

If providing time as a string, and no date part is provided (e.g. "HH:MM:SS" format), it will be combined with the current local date. If the time is close to a UTC day boundary (00:00Z), the local time is checked to set the appropriate day (refer [this function](https://github.com/projecthorus/pysondehub/blob/main/sondehub/amateur.py#L27)). 

All times are assumed to be in UTC.

### Uploading with additional fields.
The add_telemetry function also accepts a selection of common telemetry fields. These are all optional - only provide what you have! An example using these is as follows:
```python
uploader.add_telemetry(
    "MYBALLOON", # Your payload callsign
    "2022-05-28T00:01:02Z", # Time - as either a datetime object or a string, e.g. "00:01:02"
    -34.0, # Latitude
    138.0, # Longitude
    10000, # Altitude
    frame=123, # Frame counter (e.g. packet number)
    sats=10, # Number of GNSS satellites in use 
    batt=3.14159, # Battery voltage (Volts)
    temp=-42.0, # Payload Temperature (˚C)
    pressure=1001.23, # Pressure (hPa)
    humidity=99, # Humidity (%)
    vel_v=-42.0, # Vertical Velocity (m/s)
    vel_h=100.0, # Horizontal Velocity (m/s)
    heading=359.0 # Heading (degrees True)
)
```

You can also add on completely custom fields by adding a `extra_fields` parameter, containing a dictionary of fields:
```python
    extra_fields={"my_field_1":5, "my_field_2":"foo", "my_field_3":-123.456},
```

Note: If the 'sats' field has been provided and is 0, the packet will be discarded. (This is an attempt to drop bogus positions from getting through to the tracker).

### Listener Metadata
You can also include listener metadata, indicating the modulation, frequency, Signal-to-noise ratio, and even receive signal strength of the received telemetry. Again, only provide these if you have them.

```python
    snr=55.0, # Signal-to-Noise Ratio of the received telemetry, in dB.
    frequency=434.123, # Frequency of the received telemetry, in MHz.
    rssi=-123.0, # Received Signal Strength, in dBm
    modulation="Test", # Modulation type of the telemetry, e.g. RTTY, Horus Binary, LoRa, WSPR
```

### Overriding Uploader Information
You can also set the uploader information (Callsign, position, etc) on a per-telemetry-packet basis by adding this to the add_telemetry call:
```
    uploader_callsign="SOME_OTHER_CALL",
    uploader_position=[0.15,0.15,0] # Latitude, Longitude, Altitude
```

This may be useful if uploading telemetry received via some other means, e.g. WSPRnet.

Note that you can only specify one callsign - if you want to indicate that a telemetry packet has been received by multiple stations, then you will need to call add_telemetry multiple times with different uploader_callsign values.

## Shutting down the Uploader
```python
uploader.close()
```

## Examples of uploaded data
To see some examples of what is uploaded to the SondeHub-Amateur API, you can run a test script as follows:

```
python -m sondehub.amateur
```

This will output a large amount of debug information showing the packets that were generated, and what is uploaded.