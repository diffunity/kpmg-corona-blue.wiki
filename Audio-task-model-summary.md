## Speech Emotion Recognition
### Datasets
- DAIC-WOZ Database [Link](https://dcapswoz.ict.usc.edu/) | [Detail](https://dcapswoz.ict.usc.edu/wwwutil_files/DAICWOZDepression_Documentation.pdf)
  - Each participant's depression is scored by PHQ-8
  - If the PHQ score is more than 10 points, the subject is diagnosed with depression.

### Process
For Speech Emotion Recognition
- Decode base64 to wav
- Split voice by silence
- Normalize the volume of audio
- Extract features through ZCR, stft, mfcc, etc.
- Predict the emotions of individual chunks add up the results.

For Text Sentiment Analysis
- Convert wav to raw format.
- Recognize the voice of raw format through [ETRI API](https://aiopen.etri.re.kr/guide_recognition.php)
 
### Demo
You can run voice_demo.ipynb directly by linking it to Google Colaboratory. [Link](https://colab.research.google.com/drive/1qsgt-7xvCmvtI6asVlJy4iW1jMS1xXQG?usp=sharing) 

### Related Papers
- The Distress Analysis Interview Corpus of human and computer interviews [Link](http://www.lrec-conf.org/proceedings/lrec2014/pdf/508_Paper.pdf)
- The PHQ-8 as a measure of current depression in the general population [Link](https://reseauconceptuel.umontreal.ca/rid=1W9Y6GXD8-GWZNGK-197X/The%20PHQ-8%20as%20a%20measure%20of%20current%20depression.pdf)
- COVAREP – A COLLABORATIVE VOICE ANALYSIS REPOSITORY FOR SPEECH TECHNOLOGIES [Link](https://covarep.github.io/covarep/pdfs/COVAREP_ICASSP14.pdf)
- A review of depression and suicide risk assessment using speech analysis [Link](https://www.schererstefan.net/assets/files/papers/1-s2.0-S0167639315000369-main.pdf)
- Speech Emotion Recognition Using Deep Neural Network and Extreme Learning Machine [Link](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/IS140441.pdf)

### Implementation
- Speech Emotion Recognition [Code](https://www.kaggle.com/shivamburnwal/speech-emotion-recognition)
  - Speech emotion classifier trained with 4 datasets [Crema-D](https://www.kaggle.com/ejlok1/cremad) | [Ravdess](https://zenodo.org/record/1188976) | [Savee](http://kahlan.eps.surrey.ac.uk/savee/) | [Tess](https://tspace.library.utoronto.ca/handle/1807/24487)

### Other github pages on emotion recognition to look into
- https://github.com/xuanjihe/speech-emotion-recognition
- https://github.com/harry-7/speech-emotion-recognition
- https://github.com/x4nth055/emotion-recognition-using-speech