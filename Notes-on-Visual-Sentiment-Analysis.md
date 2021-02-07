## Visual Sentiment Analysis

> (generally ordered in reverse chronological order)

### Datasets

* Twitter T4SA [Link](http://www.t4sa.it/)
* Visual Sentiment Ontology [Link](https://visual-sentiment-ontology.appspot.com/)

### Related Papers

* [Visual Sentiment Analysis for Social Images Using Transfer Learning Approach](https://www.researchgate.net/publication/309588103_Visual_Sentiment_Analysis_for_Social_Images_Using_Transfer_Learning_Approach)

  * Utilized GoogLeNet pre-trained model and fine-tuned on 1200+ twitter datasets (introduced in PCNN) for VSA

* [Cross-Media Learning for Image Sentiment Analysis in the Wild](https://openaccess.thecvf.com/content_ICCV_2017_workshops/papers/w5/Vadicamo_Cross-Media_Learning_for_ICCV_2017_paper.pdf)

  * end-to-end pipeline for labelling unlabelled datasets and training classification models (points on NLP will be omitted)

  * Focuses on sentiment polarity of images. Predicts between negative, neutral, positive

  * Fine-tunes VGG and AlexNet on their T4SA dataset

* [Robust Image Sentiment Analysis Using Progressively Trained and Domain Transferred Deep Networks](https://arxiv.org/pdf/1509.06041.pdf)

  * Uses machine generated datset from Flickr (VSO)

  * Suggests new dataset of Twitter, generated using Amazon Mechanical Turk (AMT)

  * intends to tackle 2 problems
    1. how to learn with large scale weakly labeled training data
    2. how to generalize and extend the learned model across domains

  * Introduces PCNN (Progressive CNN), where the CNN is first trained on the whole dataset, and then re-trained on a subset of the dataset which the model has predicted more confidently.

* [Survey on Visual Sentiment Analysis](https://arxiv.org/pdf/2004.11639.pdf#:~:text=Visual%20Sentiment%20Analysis%20aims%20to,a%20large%20body%20of%20research.)

* [Visual and Textual Sentiment Analysis using Deep Fusion CNN](https://arxiv.org/pdf/1711.07798v1.pdf)

### Implementations

* https://github.com/imatge-upc/sentiment-2017-imavis

* https://github.com/fabiocarrara/visual-sentiment-analysis (implementation of the paper "Cross-Media Learning ...")

* iPhone version (?)
  * https://github.com/cocoa-ai/SentimentVisionDemo

* https://github.com/sherleens/WSCNet
  * does not have pre-trained models though...

### General Notes on Visual Sentiment Analysis

* Not many research done (so they say...)

* Visual sentiment analysis involves high-level abstraction

* Most data are machine-labelled and hence data is noisy (for both training and testing)

* Subjectivity in image sentiments is an imporant issue (highly subjective)


### Other github pages on emotion recognition to look into

* https://github.com/roshansridhar/Multimodal-Sentiment-Analysis

* https://github.com/declare-lab/MELD
