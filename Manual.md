## How to use the API
There are two way to consume the API:

* Cached access `http://127.0.0.1:8000/images`
* Force server to check updates `http://127.0.0.1:8000/f/images`

Aditionally, the response is available in two formats, HTML browsable and JSON by adding the sufix `.api` or `.json`. 

Examples:
* `http://127.0.0.1:8000/images.api`
* `http://127.0.0.1:8000/f/images.json`

## Caching images
Once the images are downloaded by first time they will be optimized and stored in the server