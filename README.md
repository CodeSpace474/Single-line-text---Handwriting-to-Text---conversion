# Handwritten Text Recognition using TrOCR (PyTorch)

## Project Description

This project demonstrates **Handwritten Text Recognition (HTR)** using a pre-trained deep learning model from the Transformers library. The program takes an image containing handwritten text and converts it into machine-readable text.

The implementation uses **Microsoft's TrOCR (Transformer-based Optical Character Recognition)** model, which combines a Vision Transformer (ViT) encoder and a Transformer decoder to recognize handwritten text from images.

This script loads a pre-trained model, processes a handwriting image, performs inference, and outputs the recognized text.

## Objective

The objective of this project is to automatically **detect and convert handwritten text from images into digital text** using deep learning techniques.

## Technologies and Libraries Used

Programming Language:

* Python 3

Libraries:

* PyTorch – Deep learning framework used for model execution
* Transformers – Provides the TrOCR model and processor
* Pillow (PIL) – Used for image loading and processing

Machine Learning Model:

* Pretrained **TrOCR Base Handwritten Model** from Microsoft

## Model Details

Model Name:

```
microsoft/trocr-base-handwritten
```

Model Architecture:

* Vision Transformer (ViT) Encoder – Extracts visual features from the input image
* Transformer Decoder – Converts image features into text tokens

The model is trained on large datasets of handwritten text and can recognize various handwriting styles.

## How the Code Works

1. Import Required Libraries
   The script imports PyTorch, Pillow, and the Transformers library to load and run the TrOCR model.

2. Load the Pre-trained Model
   The processor and model are loaded from Hugging Face's model hub.

   ```
   processor = TrOCRProcessor.from_pretrained("microsoft/trocr-base-handwritten")
   model = VisionEncoderDecoderModel.from_pretrained("microsoft/trocr-base-handwritten")
   ```

   During the first run, the model weights (~300 MB) are automatically downloaded.

3. Load the Input Image
   The handwriting image is loaded using Pillow.

   ```
   image = Image.open("your_handwriting_sample.jpg").convert("RGB")
   ```

4. Preprocess the Image
   The processor converts the image into tensor format suitable for the neural network.

5. Generate Text Predictions
   The model performs inference and generates predicted token IDs representing text.

6. Decode the Output
   The predicted tokens are converted into readable text.

   ```
   generated_text = processor.batch_decode(generated_ids, skip_special_tokens=True)[0]
   ```

7. Display the Result
   The recognized text is printed to the console.

## Input Requirements

The input must be an image containing handwritten text.

Example file:

```
your_handwriting_sample.jpg
```

Supported formats include:

* JPG
* PNG
* JPEG

For best results:

* Use clear, well-lit images
* Ensure text is horizontally aligned
* Avoid heavy noise or blur

## Output

The program outputs the recognized text in the console.

Example:

```
Recognized Text: Hello world this is a handwriting test
```

## How to Run the Project

Step 1: Install Required Libraries

```
pip install torch transformers pillow
```

Step 2: Place your handwriting image in the project folder.

Step 3: Rename the image or update the file path in the script:

```
Image.open("your_handwriting_sample.jpg")
```

Step 4: Run the script

```
python handwriting_recognition.py
```

The program will load the model and print the recognized text.

## Applications

Handwritten text recognition systems can be used in many real-world applications:

* Digitizing handwritten documents
* Automatic form processing
* Historical manuscript transcription
* Smart note-taking systems
* Postal address recognition
* Document archiving

## Possible Improvements / Future Work

* Add support for multiple images
* Create a graphical user interface (GUI)
* Allow users to upload images dynamically
* Improve preprocessing (noise removal, cropping)
* Support real-time camera-based handwriting recognition
* Export results to text files or PDFs

## Conclusion

This project demonstrates how modern transformer-based models like **TrOCR** can be used to perform accurate handwritten text recognition. By combining computer vision and natural language processing, the system can effectively convert handwritten content into digital text using a simple Python script.
