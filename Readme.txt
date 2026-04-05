Cotton Disease Detection Model
Accuracy: 96%

Setup:
Download the "Disease Detection" folder.
Create a new virtual environment.


Install dependencies using:
    pip install -r requirements.txt
The code runs directly on Google Colab or Kaggle.


Files Explaintaion:
- Original Dataset: The original, unaltered SAR-CLD 2024 Dataset (2100 images)
- Augmented: Custom augmentation on Original Dataset (14000 images; Contains Train, Validate & Test sets)
- 1_augment_dataset.ipynb: The code used to perform the augmentation
- 2_train_finale.ipynb: Code used to train the model on Augmented Dataset
- 3_inference.ipynb: Code to run inference on 210 images in Augmented/Train.
- CV_Horizon_Hunters.pptx: The presentation in PPTX format
- Accuracy_Graph.png: Model's training accuracy and validation_accuracy graphs
- Loss_Graph.png: Model's training loss and validation_loss graphs
- Documentation.docx: Documentation file
- requirements.txt
- trained_model.keras: Trained model, saved in .keras format

To Run Inference:
Open and run: 3_inference.ipynb
Make the changes to varibles MODEL_PATH & DATA_DIR.
Test dataset path: Augmented/Test/ (Already stored 210 images for testing)


Model Classes:
Healthy Leaf
Bacterial Blight
Curl Virus
Herbicide Growth Damage
Leaf Hopper Jassids
Leaf Reddening
Leaf Variegation
