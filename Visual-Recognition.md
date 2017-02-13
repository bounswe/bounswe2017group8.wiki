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

In this example, we can see that Watson API is able to detect and recognize the face of one of the prominent 
intellectuals of our time.

### Custom Classifiers

The default classifier is usually able to detect if a robot is present in an image we give as an input. But we might not be content with such a broad specification. We might want the classifier to be able to determine the specific robot model in our image. Unfortunately, this is not possible if we use the default classifier IBM provides us. This is when training our custom classifier would prove useful.

Let us assume there are 4 different robot models we are interested in and we  would like to be able to tell them apart. The robot models are: Baxter, Asimo, R2D2 and Naobot. We can gather some images from the Internet and create a data set. Some example images are as follows (to access the complete data set used in this example click [here](https://github.com/rvarol/IBM_Watson/tree/master/images/robots)):

**Baxter:**

<img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/baxter/baxter01.jpg" alt="Baxter 1" height="120"><img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/baxter/baxter02.png" alt="Baxter 2" height="120"><img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/baxter/baxter03.jpg" alt="Baxter 3" height="120">

**ASIMO:**

<img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/asimo/asimo_01.jpg" alt="ASIMO 1" height="120"><img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/asimo/asimo_02.jpg" alt="ASIMO 2" height="120"><img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/asimo/asimo_03.jpg" alt="ASIMO 3" height="120">

**R2D2:**

<img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/r2d2/r2d2_01.jpg" alt="R2D2 1" height="120"><img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/r2d2/r2d2_02.jpg" alt="R2D2 2" height="120"><img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/r2d2/r2d2_03.jpg" alt="R2D2 3" height="120">

**Naobot:**

<img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/naobot/naobot01.jpg" alt="Naobot 1" height="120"><img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/naobot/naobot02.jpg" alt="Naobot 2" height="120"><img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/naobot/naobot03.png" alt="Naobot 3" height="120">

The IBM Watson API requires each distinct class of images to be uploaded as a zip file  named ````{class_name}_positive_examples.zip````, where ````{class_name}```` is the name we would like to give to this class of images. We can also provide negative images which we don't want our classifier to associate with any of our classes. Negative images can be useful if we know that our classifier might encounter some images that look like one of our classes but is not quite what we want.

We can use the following curl command to train a classifier using our example data set:

````python
curl -X POST -F "baxter_positive_examples=@baxter_positive_examples.zip" -F "asimo_positive_examples=@asimo_positive_examples.zip" -F "r2d2_positive_examples=@r2d2_positive_examples.zip" -F "naobot_positive_examples=@naobot_positive_examples.zip" -F "name=robots" "https://gateway-a.watsonplatform.net/visual-recognition/api/v3/classifiers?api_key={api_key}&version=2016-05-20"
````

The ````name```` parameters specifies the name we would like to give to our classifier. This request will be responded with a JSON data similar to the following:

````json
{
    "classifier_id": "robots_699593515",
    "name": "robots",
    "owner": "f2bf8eb3-d845-4929-9f89-29aa390c109c",
    "status": "training",
    "created": "2017-02-13T08:11:30.260Z",
    "classes": [
        {"class": "r2d2"},
        {"class": "naobot"},
        {"class": "baxter"},
        {"class": "asimo"}
    ]
}
````

We want to note the classifier ID somewhere as we will need to use it when we want to invoke this classifier later. Now let us use this classifier to identify a robot in an image that is not in our training data set, such as the following:

<img src="https://github.com/rvarol/IBM_Watson/blob/master/images/robots/robottest01.jpg" alt="ASIMO Test Image" height="360">

As response we get the following JSON code:

````python
{
  "images": [
    {
      "image": "test02.jpg",
      "classifiers": [
        {
          "classes": [
            {
              "score": 0.950742,
              "class": "asimo"
            },
            {
              "score": 0.154836,
              "class": "naobot"
            }
          ],
          "classifier_id": "robots_699593515",
          "name": "robots"
        }
      ]
    }
  ],
  "custom_classes": 4,
  "images_processed": 1
}
````

Our custom classifier has successfully identified the robot in out test image. From this example we can see that even with such a scarce data set as we have used in this example, we can still train a reasonable classifier to identify different models of robots. With more data, this API can be used for very interesting applications.

### Further Exploration

Here are some external links you can use to learn more about this API.

* [Visual Recognition Service Documentation](https://www.ibm.com/watson/developercloud/doc/visual-recognition/)
* [Visual Recognition API Reference](https://www.ibm.com/watson/developercloud/visual-recognition/api/v3/)
* [Visual Recognition Demos](https://visual-recognition-demo.mybluemix.net/)
* [Custom Image Classifier with Visual Recognition (Youtube)](https://www.youtube.com/watch?v=vnWblT50w1Y)

### Sources

* [Visual Recognition API Reference](https://www.ibm.com/watson/developercloud/visual-recognition/api/v3/)