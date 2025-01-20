# General workflow
We used a custom Python class (see [The Batchrequest class](#The Batchrequest class)) to handle API requests.

# Provider-specific modules
Each identification provider requires different parameters for requests to their APIs. For our analyses, we compared iNaturalist, Flora Incognita, FlorID, and Pl@ntNet. Respective functions to send API requests to these providers can be found in separate Python scripts within [py3/requests](https://github.com/ManuelPopp/SwissPlantCV/blob/main/py3/requests):

| Identification provider | Script |
|=========================|========|
| iNaturalist             | [inaturalistcv.py](https://github.com/ManuelPopp/SwissPlantCV/blob/main/py3/requests/inaturalistcv.py) |
| FlorID                  | [florid.py](https://github.com/ManuelPopp/SwissPlantCV/blob/main/py3/requests/florid.py) |
| Pl@ntNet                | [plantnet.py](https://github.com/ManuelPopp/SwissPlantCV/blob/main/py3/requests/plantnet.py) |

Note that as of writing of the study, Flora Incognita did not offer a public API. Thus, our approach was to write the images and some metadata to folders and send them to the Flora Incognita developers. They ran their model and sent back to us some API-response-like JSON strings which we ingested into our database.

# The Batchrequest class
The current version of the Batchrequest class is defined in [py3/requests/batchrequest_v201.py](https://github.com/ManuelPopp/SwissPlantCV/blob/main/py3/requests/batchrequest_v201.py)