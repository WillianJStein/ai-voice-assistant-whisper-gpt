\# AI Voice Assistant (Whisper + GPT + TTS)



!\[AI](https://img.shields.io/badge/AI-Voice\_Assistant-8A2BE2?style=for-the-badge)

!\[Python](https://img.shields.io/badge/Python-00FFFF?style=for-the-badge)

!\[Speech](https://img.shields.io/badge/Speech-AI-8A2BE2?style=for-the-badge)

!\[LLM](https://img.shields.io/badge/LLM-GPT-00FFFF?style=for-the-badge)



\---



\## Overview



This project implements a voice-based artificial intelligence assistant capable of understanding, processing, and responding to user input using speech technologies and large language models.



It demonstrates a complete pipeline integrating Speech-to-Text (STT), language understanding, and Text-to-Speech (TTS), enabling real-time voice interaction.



\---



\## Architecture



Audio Input  

→ Speech-to-Text (Whisper)  

→ Language Detection  

→ Prompt Engineering + GPT Processing  

→ Text-to-Speech (gTTS)  

→ Audio Output  



\---



\## Features



\- Speech recognition using Whisper  

\- Automatic language detection  

\- Context-aware responses via prompt engineering  

\- Multilingual interaction  

\- Text-to-speech audio generation  

\- Modular and extensible pipeline  



\---



\## Tech Stack



\- Python  

\- OpenAI Whisper (Speech-to-Text)  

\- OpenAI GPT (Large Language Model)  

\- gTTS (Google Text-to-Speech)  

\- Google Colab  



\---



\## How to Run



1\. Open the notebook in Google Colab  

2\. Insert your OpenAI API Key (optional for full functionality)  

3\. Run all cells  

4\. Allow microphone access  

5\. Speak your input  



\---



\## Configuration



To enable real GPT responses, set your API key:



```python

import os

os.environ\['OPENAI\_API\_KEY'] = 'your\_api\_key\_here'


If no API key is provided, the system can run in simulation mode for demonstration purposes.



Implementation Highlights

End-to-end voice interaction pipeline

Automatic language detection using Whisper

Prompt engineering for structured and controlled responses

Fallback mechanism for supported TTS languages

Separation between input processing, AI reasoning, and output generation

Limitations

Requires API quota for real GPT responses

gTTS supports a limited set of languages

Audio capture depends on browser permissions (Colab environment)

Future Improvements

Web interface (Streamlit or React)

Persistent conversation memory

Real-time streaming responses

Deployment as a web service

Voice activity detection (VAD)

Author



Willian Steinbach

https://www.linkedin.com/in/williansteinbach/



Versão em Português

Visão Geral



Este projeto implementa um assistente de voz com inteligência artificial capaz de compreender, processar e responder comandos utilizando tecnologias de reconhecimento de fala e modelos de linguagem.



O sistema realiza um fluxo completo de processamento de voz, desde a captura do áudio até a geração de uma resposta em áudio.



Arquitetura



Áudio

→ Speech-to-Text (Whisper)

→ Detecção automática de idioma

→ Processamento com GPT (engenharia de prompt)

→ Text-to-Speech (gTTS)

→ Áudio



Funcionalidades

Reconhecimento de fala com Whisper

Detecção automática de idioma

Respostas inteligentes com IA

Geração de resposta em áudio

Suporte a múltiplos idiomas

Pipeline modular e organizado

Tecnologias

Python

Whisper

GPT

gTTS

Google Colab

Execução

Abra o notebook no Google Colab

Insira sua API Key (opcional)

Execute todas as células

Autorize o uso do microfone

Fale para interagir com o sistema

Observações



O projeto pode funcionar em modo simulado caso não haja uma API ativa configurada.



Melhorias Futuras

Interface web interativa

Memória de conversação

Deploy em produção

Integração com APIs externas


