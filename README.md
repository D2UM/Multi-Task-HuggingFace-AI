# 🚀 AI Multitool - Google Colab Edition

A comprehensive AI-powered toolkit that performs multiple NLP and generative AI tasks directly in Google Colab. This all-in-one interface provides sentiment analysis, text summarization, translation, text-to-speech, and image generation capabilities.

![Colab](https://colab.research.google.com/assets/colab-badge.svg)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Models-yellow)
![PyTorch](https://img.shields.io/badge/PyTorch-2.5.1%2Bcu124-red)

## 🌟 Features

| Feature | Model Used | Description |
|---------|------------|-------------|
| 📊 **Sentiment Analysis** | Transformers Pipeline | Analyze text sentiment (positive/negative) |
| 🏷️ **Named Entity Recognition** | Transformers Pipeline | Identify and group entities in text |
| 📝 **Text Summarization** | Transformers Pipeline | Generate concise summaries of long text |
| 🌍 **Translation** | Helsinki-NLP/opus-mt-en-hy | English to Armenian translation |
| 🔊 **Text-to-Speech** | Microsoft SpeechT5 | Convert text to natural speech audio |
| 🎨 **Text-to-Image** | Stable Diffusion 2 | Generate images from text descriptions |

## 🚀 Quick Start in Google Colab

### One-Click Launch
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/your-username/your-repo/blob/main/ai_multitool.ipynb)

### Step-by-Step Setup

1. **Open Google Colab**
   - Go to [Google Colab](https://colab.research.google.com/)
   - Create a new notebook or upload this one

2. **Set up Hugging Face Token**
   - Create an account at [Hugging Face](https://huggingface.co/)
   - Get your access token from [Settings → Access Tokens](https://huggingface.co/settings/tokens)
   - In Colab, click the 🔑 key icon in the left sidebar
   - Add a new secret named `HF_TOKEN` with your Hugging Face token

3. **Run the Application**
   - Copy and paste the entire code into a Colab cell
   - Run the cell to install dependencies and launch the interface
   - The Gradio interface will open with a public URL

## 📋 Prerequisites

- **Google Colab Account** (free)
- **Hugging Face Account** (free)
- **Hugging Face Access Token**
- **GPU Runtime** (recommended for faster processing)

### Enabling GPU in Colab
```python
# Check if GPU is available
import torch
print(f"GPU available: {torch.cuda.is_available()}")
print(f"GPU name: {torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'None'}")
```

To enable GPU:
1. Runtime → Change runtime type
2. Select "GPU" as Hardware accelerator
3. Click "Save"

## 🛠️ Installation & Setup

The code automatically handles all installations:

```python
# Dependencies installed automatically:
# - PyTorch 2.5.1 with CUDA 12.4
# - Transformers 4.48.3
# - Datasets 3.2.0
# - Diffusers
# - Gradio
# - SoundFile
```

## 🎯 Usage Guide

### 1. **Sentiment Analysis**
- **Input**: Any English text
- **Output**: Sentiment label (POSITIVE/NEGATIVE) with confidence score
- **Use Case**: Product reviews, social media monitoring

### 2. **Named Entity Recognition**
- **Input**: Text containing names, organizations, locations
- **Output**: Identified entities with their types
- **Use Case**: Document analysis, information extraction

### 3. **Text Summarization**
- **Input**: Long paragraphs or articles
- **Output**: Concise summary (25-50 words)
- **Use Case**: News articles, research papers

### 4. **English to Armenian Translation**
- **Input**: English text
- **Output**: Armenian translation
- **Use Case**: Cross-language communication

### 5. **Text to Speech**
- **Input**: Any text (English)
- **Output**: Audio file (WAV format)
- **Features**: Natural sounding voice with speaker embeddings

### 6. **Text to Image**
- **Input**: Descriptive text prompt
- **Output**: Generated image (512x512 pixels)
- **Model**: Stable Diffusion 2
- **Use Case**: Creative content generation

## 💡 Example Inputs

### For Sentiment Analysis
```
"The product is amazing and works perfectly! Highly recommended."
```

### For Named Entity Recognition
```
"Apple Inc. was founded by Steve Jobs in Cupertino, California."
```

### For Summarization
```
"Artificial intelligence is transforming various industries including healthcare, finance, and education. Machine learning algorithms can now diagnose diseases, predict stock markets, and personalize learning experiences for students."
```

### For Translation
```
"Hello, how are you today?"
```

### For Text to Speech
```
"Welcome to our AI multitool application. This text will be converted to speech."
```

### For Text to Image
```
"A serene landscape with mountains and a lake at sunset, digital art"
```

## 🔧 Technical Details

### Models Used
- **Sentiment Analysis**: Default transformer model
- **NER**: Default transformer model with entity grouping
- **Summarization**: Default transformer model
- **Translation**: `Helsinki-NLP/opus-mt-en-hy`
- **Text-to-Speech**: `microsoft/speecht5_tts`
- **Text-to-Image**: `stabilityai/stable-diffusion-2`

### Hardware Requirements
- **GPU**: Recommended for all tasks (especially image generation)
- **RAM**: Minimum 12GB for Stable Diffusion
- **Storage**: ~10GB for model downloads

## 🚨 Troubleshooting

### Common Issues

1. **"CUDA out of memory"**
   - Restart runtime: Runtime → Restart session
   - Use smaller batch sizes
   - Clear cache: `torch.cuda.empty_cache()`

2. **Hugging Face token errors**
   - Verify token in Colab secrets
   - Check token permissions at Hugging Face

3. **Model download failures**
   - Check internet connection
   - Verify Hugging Face token

4. **Audio not playing**
   - Check if audio file was generated
   - Use `Audio(audio_filepath)` to play manually

### Performance Tips

- **Use GPU runtime** for faster inference
- **Keep text reasonable length** for summarization (<1000 words)
- **Use descriptive prompts** for image generation
- **Close other Colab tabs** to free up memory

## 🔒 Privacy & Security

- All processing happens locally in your Colab session
- No data is stored permanently
- Hugging Face token is securely stored in Colab secrets
- Generated files are temporary and session-specific

## 🌐 API Reference

### Main Function
```python
process_text(task, text)
```
- **task**: One of the six available tasks
- **text**: Input text to process
- **returns**: Tuple of (text_output, audio_filepath, image)

## 📁 Output Files

- **Audio**: Saved as `speech.wav` in current directory
- **Images**: Generated as PIL images, displayed in interface
- **Text Results**: Displayed directly in the Gradio interface

## 🎨 Customization

### Adding New Tasks
You can extend the toolkit by adding new functions:

```python
def new_task(text):
    # Your implementation here
    return result

# Add to process_text function
elif task == "New Task":
    return new_task(text), None, None
```

### Modifying Models
Change model names in the pipeline constructors:
```python
classifier = pipeline("sentiment-analysis", 
                     model="specific-model-name", 
                     device="cuda")
```

## 📞 Support

- **Hugging Face Documentation**: [https://huggingface.co/docs](https://huggingface.co/docs)
- **Gradio Documentation**: [https://gradio.app/docs](https://gradio.app/docs)
- **PyTorch Documentation**: [https://pytorch.org/docs](https://pytorch.org/docs)

## 📄 License

This project is provided for educational and research purposes. Please check the license terms of individual models:
- [Stable Diffusion License](https://huggingface.co/stabilityai/stable-diffusion-2)
- [SpeechT5 License](https://huggingface.co/microsoft/speecht5_tts)
- [OPUS-MT License](https://huggingface.co/Helsinki-NLP/opus-mt-en-hy)

---

**Happy AI Experimenting!** 🚀

*Note: This tool is designed for Google Colab and may require modifications for local deployment.*
