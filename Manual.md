## How to use the API
To use the API simply make a GET request to the following URL:

* Cached access `http://127.0.0.1:8000/images`

It is possible to force the server to check if there are changes in the sources if so, fetch this content.
* Force server to check updates `http://127.0.0.1:8000/images?f`

### Output format
Aditionally, the response is available in two formats, HTML browsable and JSON by adding the sufix `.api` or `.json`. 

Examples:
* `http://127.0.0.1:8000/images.api`
* `http://127.0.0.1:8000/f/images.json`

## Caching images
Once the images are downloaded by first time they will be optimized and stored in the server