## Visual Recognition

Visual Recognition is an extension of the Watson API that can be used to obtain information about the contents of an image. It can be used for image classification, object recognition, face detection and recognition and similar image analysis operations.

### Image Classification

The most basic operation that can be done using this API is to use it to classify an image using the default classifiers of the Watson API. This API can be reached by using ````GET /v3/classify```` request for classifying an image with a URL or using ````POST /v3/classify```` request for classifying an image by uploading it to the server. 

A curl command for sending a GET request along with an image URL has the following structure:

````python
curl -X GET "https://gateway-a.watsonplatform.net/visual-recognition/api/v3/classify?api_key={api_key}&url={image_url}&version=2016-05-19"
````
A curl command for sending a POST request along with a local image has the following structure:

````python
curl -X POST -F "images_file=@{image_path}" "https://gateway-a.watsonplatform.net/visual-recognition/api/v3/classify?api_key={api_key}&version=2016-05-20"
````

Here is an example image that can be given as an input to the image classifier: 

![Meerkats](https://upload.wikimedia.org/wikipedia/commons/3/36/Meerkat_Calgary_zoo.jpg "Meerkat")

The resulting JSON response for this image is as follows:

````json
{
    "custom_classes": 0,
    "images": [
        {
            "classifiers": [
                {
                    "classes": [
                        {
                            "class": "meerkat",
                            "score": 0.874,
                            "type_hierarchy": "/animal/mammal/carnivore/meerkat"
                        },
                        {
                            "class": "carnivore",
                            "score": 0.991
                        },
                        {
                            "class": "mammal",
                            "score": 0.991
                        },
                        {
                            "class": "animal",
                            "score": 0.991
                        },
                        {
                            "class": "suricate",
                            "score": 0.788,
                            "type_hierarchy": "/animal/mammal/carnivore/suricate"
                        },
                        {
                            "class": "slender-tailed meerkat",
                            "score": 0.618,
                            "type_hierarchy": "/animal/mammal/carnivore/slender-tailed meerkat"
                        }
                    ],
                    "classifier_id": "default",
                    "name": "default"
                }
            ],
            "resolved_url": "https://upload.wikimedia.org/wikipedia/commons/3/36/Meerkat_Calgary_zoo.jpg",
            "source_url": "https://upload.wikimedia.org/wikipedia/commons/3/36/Meerkat_Calgary_zoo.jpg"
        }
    ],
    "images_processed": 1
}
````

As can be understood from this example, the classifier correctly understands the content of the image with a relatively high confidence score.

### Face Detection

Face detection tool of the Visual Recognition API can be used to locate faces in an image and obtain information about them such as the estimated age and gender. For some famous faces, it can also be used as a face recognition tool out of the box.

A curl command for sending a GET request along with an image URL has the following structure:

````python
curl -X GET "https://gateway-a.watsonplatform.net/visual-recognition/api/v3/detect_faces?api_key={api_key}&url={image_url}&version=2016-05-20"
````

A curl command for sending a POST request along with a local image has the following structure:

````python
curl -X POST -F "images_file=@{image_path}" "https://gateway-a.watsonplatform.net/visual-recognition/api/v3/detect_faces?api_key={api-key}&version=2016-05-20"
````
Here is an example input image that can be given to the face detection tool:

<img src="https://citelighter-cards.s3.amazonaws.com/p1781n464flfk1v72o391s101lh40_16128.jpg" alt="Noam Chomsky" width="480">

The resulting JSON response is as follows:

````json
{
    "images": [
        {
            "faces": [
                {
                    "age": {
                        "min": 65,
                        "score": 0.670626
                    },
                    "face_location": {
                        "height": 319,
                        "left": 620,
                        "top": 103,
                        "width": 289
                    },
                    "gender": {
                        "gender": "MALE",
                        "score": 0.99593
                    },
                    "identity": {
                        "name": "Noam Chomsky",
                        "score": 0.731059,
                        "type_hierarchy": "/people/writers/noam chomsky"
                    }
                }
            ],
            "image": "chomsky.jpg"
        }
    ],
    "images_processed": 1
}
````

In this example, we can see that Watson API is able to detect and recognize the face of one of the prominent intellectuals of our time.