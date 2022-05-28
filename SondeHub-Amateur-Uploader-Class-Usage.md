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

```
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
```
uploader.upload_station_position(
    "MYCALL",
    [-34.0, 138.0, 100], # [latitude, longitude, altitude]
    mobile=True
)
``` 

## Uploading Payload Telemetry


# Shutting down the Uploader
```python
uploader.close()
```