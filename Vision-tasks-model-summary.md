# Vision Models

> 3 Computer Vision models are used in the analysis of images and videos

## Face Recognition

> [Github](https://github.com/ageitgey/face_recognition)

* Brief Notes

Facial recognition is a task of identifying faces in a given image, including face matching and many more. The facial recognition model was implemented using the open-sourced face recognition module. The module mainly uses the latest face recognition model released by dlib with additional implementations of CNNs.

More details on the face recognition module can be found in the link provided

* Usage

Face recognition was used to identify if the collected image contains the user's face. The image is analyzed on different models (VSA or FER)  according to the classification results from this model.

## Visual Sentiment Analysis

> [Dataset Link](http://www.t4sa.it/)  |  [Github](https://github.com/fabiocarrara/visual-sentiment-analysis)

* Brief Notes

Visual Sentiment Analysis (VSA) is a task mainly focused on sentiment analysis of images. The VSA model is trained on Twitter for Sentiment Analysis (T4SA) dataset, released by the authors of the model. The dataset comprises of images posted on Twitter along with texts. The authors classified the textual contents of the Twitter post (negative, neutral, positive sentiments) and used the results as labels for the images that were posted with the text.

Pretrained VGG and Hybrid-CNNs were finetuned on T4SA dataset and the authors released the trained weights.

More details on the dataset and the models can be found in the link provided.

* Usage

VSA model is used for the sentiment analysis of images posted on social media that does not contain user's face, classifying them as either negative, neutral or positive.

## Facial Emotion Recognition

> [Paper](https://arxiv.org/pdf/2001.06338.pdf)  |  [Github](https://github.com/siqueira-hc/Efficient-Facial-Feature-Learning-with-Wide-Ensemble-based-Convolutional-Neural-Networks)

* Brief Notes

Facial Emotion Recognition (FER) is a task of classifying the emotions of given images of human faces. The FER model was trained on two datasets, namely AffectNet and FER+ - the latter contains face images with 8 emotion labels; the former contains face images with 8 emotion labels, and arousal and valence levels. The authors used ensembles of CNN models with shared latent representations of images.

More details on the model can be found in the link provided.

* Usage

FER model is used for emotion classification of faces from both images and videos.

## Overall Structure

* Image analysis structure

![](https://github.com/diffunity/kpmg-corona-blue/blob/vision/vision_model/images/image_UML.jpg)

* Video analysis structure

![](https://github.com/diffunity/kpmg-corona-blue/blob/video/video_model/images/video_UML.jpg)