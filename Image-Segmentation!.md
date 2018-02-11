Probably should do an overview of the challenges of image segmentation in medicine...

Example of Elastic Deformation for Data Augmentation: https://www.kaggle.com/bguberfain/elastic-transform-for-data-augmentation 

Semantic Segmentation 
http://blog.qure.ai/notes/semantic-segmentation-deep-learning-review
- "Assign each pixel in an object to an object class" and "delineates the boundaries of each object" 
[An overview of Image Segmentation methods](https://arxiv.org/pdf/1707.02051.pdf)
- "partition the image into semantically meaningful parts, and to classify each part into one of the pre-determined classes. You can also achieve the same goal by classifying each pixel (rather than the entire image/segment)."
- More on the definition of Semantic Segmentation vs. Image Segmentation vs. Object Detection: https://stackoverflow.com/questions/33947823/what-is-semantic-segmentation-compared-to-segmentation-and-scene-labeling


CNNs
- But Pooling (taking inputs from a neighborhood of neurons) results in the loss of information on location, which is important for segmentation. 

**2 architectures used to combat problems with pooling are Encoder-Decoder and Dilated/Atrous Convolution**

Encoder-Decoder (U-Net)
- "Encoder gradually reduces the spatial dimension with pooling layers and decoder gradually recovers the object details and spatial dimension."

Conditional Random Field Postprocesser (CRF)
- a demo here!: http://www.robots.ox.ac.uk/%7Eszheng/crfasrnndemo

In our problem we're just separating "nucleus" and "not nucleus"- are there other categories we're interested in detecting, like "cytoplasm" or "axon" etc? 

[Fluorescence Microscopy Image Segmentation Using Convolutional Neural Network With Generative Adversarial Networks](https://arxiv.org/abs/1801.07198)
- This is for 3D fluorescent images

[U-Net](https://arxiv.org/abs/1505.04597)
- Capable of working on small training sets! 
- localization: applicable to medical images, where a label is assigned to each pixel. 
- Does the data augmentation itself- "contracting path to capture context and a symmetric expanding path"
- It won this competition: http://www.celltrackingchallenge.net/


