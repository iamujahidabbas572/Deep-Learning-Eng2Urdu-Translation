# English-to-Urdu-Neural-Translator

This repository contains a Deep Learning project for Neural Machine Translation (NMT), specifically translating English text into Urdu. The model is built using TensorFlow and Keras, employing an Encoder-Decoder architecture with Bidirectional GRU layers.

## Features

- **Data Preprocessing**: Tokenization and padding of English and Urdu textual datasets.
- **Neural Network Architecture**: 
  - Embedding Layer
  - Bidirectional GRU (Gated Recurrent Unit)
  - TimeDistributed Dense layers
  - Dropout for regularization
- **Streamlit App**: Included at the end of the notebook is a basic Streamlit web application to test the translations in real-time.

## Dataset

The model is trained on a parallel corpus dataset consisting of:
- `english-corpus.txt`: The source English sentences.
- `urdu-corpus.txt`: The target Urdu translations.

## Requirements

The project requires the following libraries:
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `tensorflow`
- `scikit-learn`
- `streamlit`
- `pyngrok`

You can install the dependencies via pip:
```bash
pip install numpy pandas matplotlib seaborn tensorflow scikit-learn streamlit pyngrok
```

## Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/English-to-Urdu-Neural-Translator.git
   cd English-to-Urdu-Neural-Translator
   ```

2. **Run the Notebook:**
   Open the `EngToUrdu.ipynb` notebook in Jupyter or Google Colab and run all the cells to preprocess the data, train the model, and evaluate its performance.

3. **Inference:**
   The notebook saves the trained model (`english_to_urdu_translator_final.h5`) and the tokenizers (`english_tokenizer.pkl` and `urdu_tokenizer.pkl`). You can load these to translate custom sentences.

4. **Run Streamlit App:**
   The final cells of the notebook write a `app.py` file to run a Streamlit interface. You can run the interface directly on Colab using `pyngrok` or locally via:
   ```bash
   streamlit run app.py
   ```

## Model Architecture

The neural network is built using Keras' `Sequential` API:
1. **Embedding Layer**: To create dense word embeddings for the English vocabulary.
2. **Bidirectional GRU**: A Recurrent Neural Network layer with 256 units to capture context from both past and future words.
3. **TimeDistributed Dense Layer**: With a leaky ReLU activation for intermediate processing.
4. **Dropout Layer**: To prevent overfitting.
5. **TimeDistributed Dense Layer (Output)**: With softmax activation to predict the probability distribution over the Urdu vocabulary.
