Below is the original project proposal:

interpolating Depth Information from Monocular Images

Group Members:
David Neufeld
Sam Waggoner

Problem Statement:
Our project seeks to address the challenge of extracting accurate depth information from single monocular images, a task that is pivotal for reducing the costs of computer vision systems and enhancing the capability of various AI systems through more complete information.

Motivation:
The motivation behind selecting this paper and its methodologies lies in our fascination with computer vision and the belief that concepts learned in class can provide a solid starting point for tackling this complex problem, even though they do not cover all aspects of the data involved.

Papers Focus:
We will be focusing on the methodologies and results presented in the paper "Depth Estimation from Single Image using Machine Learning Techniques" by Chahal, Pippal, and Chaudhury, which proposes a machine learning-based approach to extract depth information from single images using deep learning and manifold learning techniques.

Methods to Be Compared or Developed:
Our project will compare and further develop two main methodologies:

Deep Learning for feature extraction from single images.
Local Linear Embedding (LLE), a manifold learning technique, for generating initial depth maps from the extracted features.

Data Sets to be Examined:
We plan to use the Make3D Dataset and the KITTI Vision Benchmark Suite for training and evaluating our models. The Make3D Dataset offers a range of outdoor scenes with ground truth depth maps, and the KITTI dataset, has more diverse urban and rural scenes captured from a moving vehicle, designed for a variety of training concerning self driving cars. This could be used to relate monocular images with depth data. I could not find information on the hardware and timeframes concerning training
Relevant References:
Chahal, N.; Pippal, M.; Chaudhury, S. (2016). Depth Estimation from Single Image using Machine Learning Techniques. Indian Institute of Technology, Delhi, India.  http://dx.doi.org/10.1145/3009977.3010019
Masoumian, A.; Rashwan, H.A.; Cristiano, J.; Asif, M.S.; Puig, D. (2021). Monocular Depth Estimation Using Deep Learning: A Review. Sensors https://doi.org/10.3390/s22145353

Group Member Roles:
David will take charge of the Deep Learning system, focusing on developing and optimizing convolutional neural networks for feature extraction.
Sam will lead the Manifold Learning component, specifically working on generating and refining depth maps using Local Linear Embedding (LLE) and related techniques.
Both members will collaborate closely across all stages of the project to ensure the integration of these components into a cohesive depth estimation system.

