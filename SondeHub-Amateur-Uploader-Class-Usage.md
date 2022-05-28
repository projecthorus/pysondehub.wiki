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


## Uploading a Chase-Car Position


## Uploading Payload Telemetry


# Shutting down the Uploader
```python
uploader.close()
```