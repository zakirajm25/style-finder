# 👔 Style Finder

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Gradio](https://img.shields.io/badge/UI-Gradio-ff69b4.svg)](https://gradio.app/)
[![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?logo=PyTorch&logoColor=white)](https://pytorch.org/)
[![IBM watsonx](https://img.shields.io/badge/IBM-watsonx.ai-0f62fe.svg)](https://www.ibm.com/watsonx)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Style Finder** is an interactive, AI-powered fashion style analyzer application. Upload an image of clothing, and the system instantly extracts visual features to find visually similar items in a database. Powered by cutting-edge computer vision and IBM Watsonx's Llama 3.2 Vision Instruct model, it generates professional retail catalog analysis and recommends matching items with their prices and links.

---

## ✨ Key Features

*   **Image Upload & Examples**: Seamlessly upload custom fashion images or test the system with predefined examples.
*   **Computer Vision Extraction**: Leverages PyTorch's pre-trained `ResNet50` model to extract rich feature embeddings from clothing images.
*   **Vector Similarity Search**: Utilizes Scikit-learn's cosine similarity to rapidly search a pre-computed vector database and identify the closest matching outfit.
*   **Advanced AI Analysis**: Integrates `meta-llama/llama-3-2-90b-vision-instruct` via **IBM watsonx.ai** to provide detailed, professional fashion descriptions and style categorization.
*   **Interactive UI**: Built entirely with Gradio, providing a clean, aesthetic, and user-friendly web interface.

## 🧠 Project Architecture / How it Works

1.  **Input**: The user uploads an image via the Gradio web interface.
2.  **Encoding**: The `ImageProcessor` resizes, normalizes, and passes the image through a ResNet50 neural network to generate a dense feature vector.
3.  **Search**: The vector is compared against thousands of pre-computed embeddings (`swift-style-embeddings.pkl`) using cosine similarity to find the nearest match.
4.  **Generation**: The original image, along with data from the matched items (names, prices, links), is sent to the Llama 3.2 Vision Instruct model via the IBM Watsonx API.
5.  **Output**: The LLM acts as a professional retail analyst, returning a beautifully formatted markdown description of the outfit and the recommended store items.

## 📁 Project Structure

```text
.
├── app.py                      # Main application script & Gradio interface
├── config.py                   # Configuration constants (Model ID, Project ID, etc.)
├── models/
│   ├── image_processor.py      # Image preprocessing, ResNet50 extraction, and similarity search
│   └── llm_service.py          # IBM Watsonx AI connection and prompt construction
├── utils/
│   └── helpers.py              # Utility functions for robust response formatting
├── examples/                   # Directory containing predefined example images
├── requirements.txt            # Python dependencies
└── swift-style-embeddings.pkl  # Pre-computed embeddings database (required)
```

## 🛠️ Prerequisites

*   Python 3.8 or higher
*   An active IBM Cloud account with access to **watsonx.ai**
*   IBM Cloud API Key (`API_KEY`)

## 🚀 Installation Instructions

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/style-finder.git
    cd style-finder
    ```

2.  **Download the Vector Database:**
    Ensure that the `swift-style-embeddings.pkl` dataset file is present in the root directory of the project.

3.  **Install Python dependencies:**
    It is recommended to use a virtual environment.
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up IBM Watsonx Credentials:**
    The application requires an IBM Cloud API key to communicate with watsonx.ai. You can set this up in your environment variables or configure it directly in your runtime environment.
    ```bash
    export API_KEY="your-ibm-cloud-api-key"
    ```

## 💻 Usage Instructions

1.  Start the Gradio application by running:
    ```bash
    python app.py
    ```
2.  The application will spin up a local server, typically accessible at `http://127.0.0.1:5000/`.
3.  Open the URL in your web browser.
4.  Upload a fashion image or select one of the provided examples.
5.  Click **"Analyze Style"** and wait a few moments for the AI to generate your personalized fashion catalog report!

## ⚙️ Configuration Details

You can modify the core behavior of the application by editing the `config.py` file:

*   **`LLAMA_MODEL_ID`**: The specific LLM used for analysis (default: `meta-llama/llama-3-2-90b-vision-instruct`).
*   **`PROJECT_ID`**: Your IBM Watsonx project ID.
*   **`REGION`**: The IBM Cloud region you are operating in (default: `us-south`).
*   **Image Settings**: Constants for `IMAGE_SIZE`, `NORMALIZATION_MEAN`, and `NORMALIZATION_STD`.
*   **`SIMILARITY_THRESHOLD`**: Adjusts how strict the vector matching should be.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.
