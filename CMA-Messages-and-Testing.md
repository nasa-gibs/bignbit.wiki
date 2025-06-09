As bignbit is a Cumulus Post-Ingestion module, its primary input is a Cumulus Message Adapter (CMA) JSON object. To start, DAACs receive Cumulus Notification Messages (CNM) from mission SDS or SIPS when a new granule is delivered to them. The CNM JSON object indicates the remote location of the granule (such as on a university server or in another S3 bucket) so that it can be uploaded to the Earthdata cloud, but does not contain the required information for running bignbit. CMA messages are passed between cumulus modules to enable further processing on a granule, such as the data transformations executed by bignbit. A CMA message is created _after_ a granule is uploaded, and contains DAAC-specific information.

The basic structure of a CMA is as follows:

* `cumulus_meta`: Contains metadata about the Cumulus deployment where the job was performed. This information is not required for testing.
* `meta`: Contains metadata about the job. This includes the S3 buckets used by the cumulus deployment, the CMR service from which to find metadata about the granule, and information about the collection.
* `payload`: Contains a `granules` key with a list of all files associated with this job. You might assume this would just be the granule itself, but in general it can include an md5 checksum, a CMR metadata JSON file, and other ancillary files.
* `exception`: Any exception from the previous step in the Cumulus process, this should always be `"None"`
* `task_config`: Optionally supply pointers to relevant information within this message.


## Potential method for automating CMA creation
1. `cumulus_meta` is not needed by bignbit so it can be left empty.
2. In `meta`, the `buckets` are based on a set naming convention for the deployment, so in theory they can be auto-determined. For `cmr` we can likely use this block in all cases:
```json
    "cmr": {
      "clientId": "POCLOUD",
      "cmrEnvironment": "UAT",
      "cmrLimit": 100,
      "cmrPageSize": 50,
      "provider": "POCLOUD",
      "username": "podaaccumulus"
    },
```
3. The `collection` information in `meta` apparently only needs a name and a version.
4. For the `payload` we need to create one object in the `granules` array, it should have the following format:
```json
      {
        "createdAt": 123456,
        "granuleId": "<basename of the granule with no extension>",
        "provider": "<sips or mission that provided data>",
        "dataType": "<dataset name>",
        "sync_granule_duration": 1234,
        "files": [
          {
            "bucket": "podaac-*-svc-private",
            "fileName": "<basename of tif or netcdf file>",
            "size": 123456,
            "checksumType": "md5",
            "checksum": "<checksum>",
            "source": "products/<alt dataset name>/<granuleId>/<fileName>",
            "type": "data",
            "key": "<dataType>/<fileName>"
          }
        ],
        "version": "1.0",
        "cmrLink": "https://cmr.uat.earthdata.nasa.gov/search/concepts/<granule ID>.umm_json",
        "cmrConceptId": "<granule ID",
        "published": true,
        "cmrMetadataFormat": "umm_json_v1_6_6",
        "post_to_cmr_duration": 123
      }
```

### Potential challenges

* Do we need to automate the creation of CMR metadata for testing as well?
* Is uploading a granule to the podaac-*-svc-protected bucket the only requirement for processing through bignbit? Or do we need to mock cumulus ingestion?
* What is the naming convention for the "alt dataset name" used in the bucket key?
* Will the `cmr` block from above be able to access metadata for products from other DAACs on our SIT/UAT venues?