# General workflow
We used a custom Python class (see [The Batchrequest class](#the-batchrequest-class)) to handle API requests.

# Provider-specific modules
Each identification provider requires different parameters for requests to their APIs. For our analyses, we compared iNaturalist, Flora Incognita, FlorID, and Pl@ntNet. Respective functions to send API requests to these providers can be found in separate Python scripts within [py3/requests](https://github.com/ManuelPopp/SwissPlantCV/blob/main/py3/requests):

| Identification provider | Script |
|-------------------------|--------|
| iNaturalist             | [inaturalistcv.py](https://github.com/ManuelPopp/SwissPlantCV/blob/main/py3/requests/inaturalistcv.py) |
| FlorID                  | [florid.py](https://github.com/ManuelPopp/SwissPlantCV/blob/main/py3/requests/florid.py) |
| Pl@ntNet                | [plantnet.py](https://github.com/ManuelPopp/SwissPlantCV/blob/main/py3/requests/plantnet.py) |

Note that as of writing of the study, Flora Incognita did not offer a public API. Thus, our approach was to write the images and some metadata to folders and send them to the Flora Incognita developers. They ran their model and sent back to us some API-response-like JSON strings which we ingested into our database.

We can use our provider-specific modules to manually send a request to a species identification provider:
```python
import florid

response = florid.post_image(
    image_files = "../../example/2963071/14298760/img_5_f.jpg"
    )

florid.species_ranking(response)
```
Note that our working directory must be the ```py3/requests``` folder (or the directory be added to the module search path) to be able to import the module like this. In our example, the first function sends an API request while the second function extracts information into a standardised format. Such a format is required so we can combine responses from multiple providers in a database.
For Pl@ntNet, note that we hard-coded the project used, since our study was focussed on Switzerland. Sending requests with project ```"k-middle-europe"``` will provide poor results for plants observed in other parts of the world. Setting ```PROJECT = "all"``` will make the API try to automatically find and use the most relevant flora.

# API endpoints
**The following information was last checked on 2025-01-21. Things might have changed since then.**

FlorID was pulled from GitLab and run as a local server, but the scripts also function with the [FlorID API](https://docs.infoflora.ch/api/florid-v1) (or the [WSL version](https://speciesid.wsl.ch/florid)). This, however, requires images to be base64 encoded. FlorID takes up to five images, along with `"lat"`, `"lon"`, and `"date"`, as well as additional parameters `"num_taxon_ids"` (number of best matches to return) and `"req_taxon_ids"` (the ID of a taxon for which the probability should be returned regardless of whether it is within the top N suggestions).

For iNaturalist, we used the `/score_image` endpoint. By default, the iNaturalist Vision API is hidden. It requires registration and approval of a project by iNaturalist. Access and API keys are only provided to approved project owners. Moreover, there are several plans, of which only the most basic one (very limited number of API requests) is free of charge. Note that several APIs exist for iNaturalist. Other iNaturalist APIs than the vision API are not for identifying species but for other purposes related to the iNaturalist platform. Payload comprised a single image, as well as `"lat"` and `"lng"` coordinates.

For Pl@ntNet, we used `https://my-api.plantnet.org/v2/identify/k-middle-europe/type=kt&api-key=<API KEY>`. Payload comprised one or multiple images along with depicted plant parts ("flower", "leaf", "fruit", "bark", or "auto"). Project type was set to "kt" (see [entry on new floras](https://my.plantnet.org/doc/newfloras) and the general [Pl@ntNet API documentation](https://my.plantnet.org/doc/openapi)).

# The Batchrequest class
The current version of the Batchrequest class is defined in [py3/requests/batchrequest_v201.py](https://github.com/ManuelPopp/SwissPlantCV/blob/main/py3/requests/batchrequest_v201.py). This class sends batches of API requests by calling functions from [Provider-specific modules](#provider-specific-modules). It uses hard-coded lists of identification provider names, as well as information on providers that accept requests containing multiple images for identification.

The script that defines the Batchrequest class was used to also implement the workflow around this class, using additional input arguments when calling the script. However, it can also be imported and used from within other scripts:
```python
from batchrequest_v201 import Batchrequest as BR
```

Note that batchrequest_v201.py imports modules that implement functions for requests to multiple identification providers. Some of these require authentication. In our automated workflow, we stored encrypted authentication credentials within a higher directory. If such a directory and valid credentials are not found, the respective modules will request user input and ask for an authentication token. In general, authentication credentials must be obtained from the respective API owner directly. If you do not own such credentials, you can remove the respective identification providers from the imports and from the list of identification providers. Alternatively to removing the imports, you can simply hit ENTER when prompted for credentials.

Now, we can set up a temporary directory to redirect logs etc.
```
import tempfile
temp_dir = tempfile.gettempdir()
```

It is required to provide the directory where the image data is stored. We included an examplary subset of the whole data set in the [/example](https://github.com/ManuelPopp/SwissPlantCV/blob/main/example) folder of this repository. When instantiating the a Batchrequest object, we also pass the lists of identification providers to which we send identification requests (when calling the entire script, hard-coded lists are used.)

```python
IMGDIR = "../../example"
batch = BR(
    img_dir = IMGDIR, out_dir = temp_dir, single = ["florid"], multi = ["florid"]
    )
```
Here, se set the image data directory to our example data set, and directed the output to our temporary directory. We selected only the FlorID identification provider, since it is the only one which (as of Jan 2025) has a publicly accessible API that does not require a subscription and/or token.
We also listed it for multi-image requests.

The class sends requests for sets of images related to a releve (= sampling plot), which requires the pickled metadata stored with the image dataset.

We can add the releve where the example images were taken by running:
```python
batch.add_releves(["L230509A"])
```
The Batchrequest uses a pickled dictionary containing metadata for the sampling locations. Usually, we would add a list of releves whose expected combined number of requests is within the (daily) limits of the most restrictive identification provider. If a quota is surpassed, the Batchrequest class will pause and sleep until the quota is renewed. This may come with some issues, especially when the internet connection is lost, authentication tokens expire, or similar. The Batchrequest class therefore stores all pending requests. They can be viewed by running
```python
batch.pending
```
If the requests are sent with the checkpoint option enabled, the Batchrequest class will save copies of itself in regular intervals. This way, if it runs into an issue, the requests can be continued by loading the Batchrequest instance. Requests are started (in this case without saving checkpoints) by running:
```python
batch.run_batch(checkpoints = False)
```

Instead of running a request for all the images of a sampling site, we can also manually call the functions the Batchrequest uses to send single or multi-image requests:
```python
# A single image request, explicitly providing a specific image file path.
batch.single_image_request(
    cv_model = "florid",
    image_path = "../../example/2963071/14298760/img_0_i.jpg",
    coordinates = (47.37300973192605, 8.47962571496833),
    date = "2023-05-09",
    organ = "i",
    releve_name = "L230509A",
    releve_id = 2963071,
    observation_id = 14298760,
    true_taxon_id = 0
    )

# Some example for multi-image request using the images of a releve
f_meta = "/path/to/dataset/META.pickle"
with open(f_meta, "rb") as f:
    metadata = pk.load(f)

imgs = ["../../example/" + f for f in metadata[14298760]["file_locations"]]

batch.multi_image_request(
    cv_model = "florid",
    image_paths = imgs,
    coordinates = (47.37300973192605, 8.47962571496833),
    date = "2023-05-09",
    organs = ['i', 'i', 'v', 's', 'i', 'f'],
    releve_name = "L230509A",
    releve_id = 2963071,
    observation_id = 14298760,
    true_taxon_id = 0
    )
```
Parameters such as date, coordinates, and organ provide additional information. These information are used by some providers, but not by others. The true taxon ID (corresponding to an ID within our taxonomic backbone) is passed to the method and appended to the response. The Batchrequest class combines input parameters, the full API response, as well as species suggestions extracted from the API response and stores the result in a dictionary. After finishing all pending requests, we used the ```.to_df()``` method of the Batchrequest class to convert the dictionary into a ```pandas.DataFrame```. This can easily be exported to .csv or Excel.