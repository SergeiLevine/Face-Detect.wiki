Welcome to the Face-Detect wiki.

In this diary i will document my progress, meetings with Royi Izhak and representatives of the National Library.

---

<h3> Meeting in the National Library </h3>

**Date:** 01.10.17 <br/>
**Time:** 09:00 AM <br/>
**Participants:** Royi Izhak, Miriam Allaluf and representative of the National Library <br />

At this meeting a general direction for this project was discussed. The problem is that the National Library has a very big database of historic images, without any tags or any documentation about who or what is presented on each image. The first stage of the solution that Royi Izhak proposed is find all the people that presented on the images and teach the computer with machine learning to recognize individuals on those images.

The cornerstones for the project as of this meeting are:

1. Face detection
2. Training classifier 
3. Face recognition with machine learning

From my research relevant articles were found that propose a very effective algorithms for clustering images:

* [Face Clustering: Representation and Pairwise Constraints](https://arxiv.org/pdf/1706.05067.pdf)

---

<h3> Meeting in AJCE </h3>

**Date:** 03.11.17 <br/>
**Time:** 09:00 AM <br/>
**Participants:** Royi Izhak <br />

At this meeting we closed all the corners and made a few corrections to our project plan.

---

**Date:** 05.11.17 <br/>
Finished setting up the environment for the project. Learning how to use OpenCV

---

**Date:** 26.11.17 <br/>
Implemented face detection using Haar Cascades. Using OpenCV i was able to detect faces on images and cut them out.

---

**Date:** 3.12.17 <br/>
Im having problems finding eyes on the faces. I need this to align the image for easier machine learning, if an image is slightly leans to a side or a person smiles making their eyes half closed the algorithm ignores the eyes, if i change threshold up or down it ignores the eyes completely or detects peoples mouths as eyes.

---

**Date:** 17.12.17 <br/>
I started working with OpenFace, its a free and open source face recognition with deep neural networks.

---


**Date:** 24.12.17 <br/>
I have implemented face recognition algorithm. Using already trained model "shape predictor 68 face landmarks" to detect facial landmarks, aligning the image so the eyes will be placed horizontally and then cutting the face out. The algorithm works only with images that have one face on them if there is more he ignores them.

---

**Date:** 31.12.17 <br/>
Using a deep neural network to embed each face from the images i have aligned and generating 128 measurements for each face.

---

**Date:** 7.1.18 <br/>
Trained a classifier from generated embeddings and ran a first face recognition test successfully 