# 🎬 AI-Powered Cinematic Advertisement Generator

An AI-driven video generation pipeline that transforms business ideas into cinematic advertisements using Large Language Models, AI image generation, text-to-speech, and automated video editing.

Developed as part of engineering work at **Roar AI Systems**.

## 🚀 Overview

Creating professional advertisements traditionally requires multiple stages of production, including scriptwriting, storyboarding, visual design, voiceover recording, and video editing.

This project automates these stages through an integrated AI pipeline.

Given a business idea or product description, the system generates a structured advertisement with cinematic storytelling, AI-generated visuals, professional narration, animated scenes, and background music.

The objective is to reduce manual video production effort through an AI-powered content generation workflow.

## ✨ Features

- **AI Storyboard Generation:** Uses Mistral LLM to generate structured, four-scene advertisement storylines.
- **Narrative-Aware Prompt Engineering:** Enhances image prompts according to the emotional context and progression of each scene.
- **AI Image Generation:** Integrates ComfyUI to generate cinematic advertisement visuals.
- **AI Voiceover Generation:** Uses Edge TTS to create natural-sounding commercial narration.
- **Cinematic Scene Animation:** Uses MoviePy to animate images with fade-in and fade-out effects.
- **Automated Video Assembly:** Combines individual scenes and voiceovers into a complete advertisement.
- **Background Music Integration:** Adds, loops, trims, and mixes background music with narration.
- **Error Handling:** Includes fallback storyboards, JSON extraction, timeout handling, and scene-level exception handling.

## 🧠 System Architecture

The system follows a sequential AI content generation pipeline.

```text
             Business Idea
                   |
                   v
           Mistral LLM
                   |
                   v
          Storyboard Generator
                   |
                   v
           Four-Scene Story
                   |
          +--------+--------+
          |                 |
          v                 v
    Image Prompt       Narration
     Enhancement      Generation
          |                 |
          v                 v
       ComfyUI            Mistral
          |                 |
          v                 v
    AI Image Output       Edge TTS
          |                 |
          v                 v
    Image Animation     Voiceover Audio
          |                 |
          +--------+--------+
                   |
                   v
             MoviePy
                   |
                   v
         Background Music Mixing
                   |
                   v
          Final MP4 Advertisement
```

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Large Language Model | Mistral |
| LLM Runtime | Ollama |
| AI Image Generation | ComfyUI |
| Text-to-Speech | Edge TTS |
| Video Processing | MoviePy |
| HTTP Communication | Requests |
| Async Execution | Asyncio, Nest Asyncio |
| Data Processing | JSON |
| Development Environment | Jupyter Notebook / PyCharm |

## 🎞️ Advertisement Story Structure

The storyboard generator follows a four-stage emotional storytelling framework:

1. **Problem Introduction:** Establishes a business challenge or operational problem.
2. **Pain Escalation:** Highlights frustration, workload, and inefficiency.
3. **AI Transformation:** Introduces the product or AI-powered solution.
4. **Success and Call to Action:** Demonstrates improved productivity and business growth.

Each scene receives context-aware visual prompts and corresponding commercial narration.

## ⚙️ How It Works

### 1. Storyboard Generation
The Mistral model receives a business idea and generates four structured scenes in JSON format.

### 2. Cinematic Prompt Enhancement
Scene-specific visual descriptions are combined with cinematic styling, lighting, emotional context, and commercial photography instructions.

### 3. Image Generation
The enhanced prompts are submitted to a locally hosted ComfyUI server through its HTTP API.

### 4. Narration Generation
Mistral generates short, emotionally appropriate voiceover scripts for each scene.

### 5. Text-to-Speech
Edge TTS converts the generated narration into audio files.

### 6. Scene Animation
MoviePy transforms generated images into video clips with cinematic fade effects and durations based on voiceover length.

### 7. Final Video Assembly
Individual clips are concatenated, background music is mixed with narration, and the final advertisement is exported as an MP4 file.

## 📋 Prerequisites

Before running the project, ensure you have:

- Python installed.
- Ollama installed and running.
- Mistral model downloaded.
- ComfyUI installed and running.
- A compatible ComfyUI workflow JSON file.
- FFmpeg available for MoviePy video processing.

## 🔧 Installation

Clone the repository:

```bash
git clone https://github.com/lakshay-manocha/Socaial_Media_Autmation_Agent_Roar_AI_Systems.git

cd Socaial_Media_Autmation_Agent_Roar_AI_Systems
```

Install the required Python packages:

```bash
pip install ollama edge-tts moviepy requests nest_asyncio
```

Download the Mistral model:

```bash
ollama pull mistral
```

Start the Ollama service and launch ComfyUI.

## ⚙️ Configuration

Update the configuration variables in the notebook according to your local environment:

```python
MODEL_NAME = "mistral"

COMFY_URL = "http://127.0.0.1:8188"

WORKFLOW_PATH = r"path/to/your/Image_Generation.json"

COMFY_OUTPUT_DIR = r"path/to/ComfyUI/output"
```

The ComfyUI workflow must contain the expected positive-prompt and save-image nodes. The current implementation uses node IDs `6` and `9`, respectively.

Configure the background music path in the video assembly function:

```python
music_path = r"path/to/background_music.mp3"
```

## ▶️ Execution

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Open `Lindin_Agent_Video.ipynb` and execute the cells in sequence.

The main pipeline is executed through:

```python
await main()
```

Provide the desired business idea in the `state["idea"]` configuration.

## 📁 Output

Generated assets are stored in the `generated_images` directory.

Typical outputs include:

- Generated scene images (in the ComfyUI output directory).
- Individual scene videos.
- Voiceover audio files.
- Final assembled advertisement.

The final video is saved as:

```text
generated_images/final_ai_commercial.mp4
```

## 🎯 Engineering Highlights

This project demonstrates practical implementation of:

- LLM-based structured content generation.
- Prompt engineering and contextual generation.
- Local AI model integration through Ollama.
- AI image generation through ComfyUI APIs.
- Asynchronous audio generation.
- Automated multimedia processing.
- Video composition and audio synchronization.
- Error handling and pipeline orchestration.

## 👨‍💻 Developer

**Lakshay Manocha**

B.Tech Computer Science and Engineering (AI & ML)  
Amity University, Noida

- GitHub: https://github.com/lakshay-manocha
- Repository: https://github.com/lakshay-manocha/Socaial_Media_Autmation_Agent_Roar_AI_Systems

---

*Developed at Roar AI Systems.*
