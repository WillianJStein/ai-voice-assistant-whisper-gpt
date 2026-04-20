# AI Voice Assistant (Whisper + GPT + TTS)

![AI](https://img.shields.io/badge/AI-Voice_Assistant-8A2BE2?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-00FFFF?style=for-the-badge)
![Speech](https://img.shields.io/badge/Speech-AI-8A2BE2?style=for-the-badge)
![LLM](https://img.shields.io/badge/LLM-GPT-00FFFF?style=for-the-badge)

---

## Overview

This project implements a voice-based artificial intelligence assistant capable of understanding, processing, and responding to user input using speech technologies and large language models.

---

## Architecture

Audio Input  
→ Speech-to-Text (Whisper)  
→ Language Detection  
→ GPT Processing  
→ Text-to-Speech (gTTS)  
→ Audio Output  

---

## Features

- Speech recognition using Whisper  
- Automatic language detection  
- Context-aware responses via prompt engineering  
- Multilingual interaction  
- Text-to-speech audio generation  

---

## Tech Stack

- Python  
- OpenAI Whisper  
- OpenAI GPT  
- gTTS  
- Google Colab  

---

## How to Run

1. Open the notebook in Google Colab  
2. Insert your OpenAI API Key  
3. Run all cells  
4. Allow microphone access  
5. Speak your input  

---

## Configuration

```python
import os
os.environ['OPENAI_API_KEY'] = 'your_api_key_here'
```

---

## Notes

This project can run in simulation mode if no API key is provided.

---

## Author

Willian Steinbach  
https://www.linkedin.com/in/williansteinbach/

---

# Versão em Português

## Visão Geral

Este projeto implementa um assistente de voz com inteligência artificial capaz de compreender, processar e responder comandos utilizando tecnologias de fala.

---

## Arquitetura

Áudio  
→ Whisper  
→ Detecção de idioma  
→ GPT  
→ gTTS  
→ Áudio  
