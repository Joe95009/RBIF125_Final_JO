# RBIF125_Final_JO
GitHub repository for class session

This project explores if we can apply a pre-trained convolutional neural network (CNN), specifically ResNet18, to accurately classify stained colorectal histopathology into nine biologically distinct tissue categories. The nine tissue categories are adipose tissue, background, debris, lymphocytes, mucus, smooth muscle, normal colon mucosa, cancer-associated stroma, and CRC epithelium. The goal is to see if a deep learning technique can effectively learn biologically meaningful tissue patterns from the stained colorectal tissue images.

The data used for this project was the PathMNIST dataset from the MedMNIST collection of biological image datasets.

To run this code click on RBIF125_Final0.ipynb file in this github repository and then click the "Open in Colab" button at the top of the page. This will open up the jupyter notebook in google colab, and before running, connect the t4 runtime GPU. Once ready click the "run all" button at the top of the google colab page. 

This project was developed entirely in google colab and the software dependencies for this notebook are saved in the requirements.txt file attached to this repository. 
These can be installed using the command: pip install -r requirements.txt
