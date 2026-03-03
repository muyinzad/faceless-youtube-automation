# 🎬 Faceless YouTube - Module 3
## AI Voiceover

---

## 3.1 ElevenLabs Setup

### Getting Started

```python
# ElevenLabs API Setup
from elevenlabs import generate, save

# Generate voice
audio = generate(
    text="Your YouTube script here...",
    voice="Rachel",
    model="eleven_multilingual_v2"
)

# Save to file
save(audio, "voiceover.mp3")
```

### Voice Selection Guide

| Voice | Gender | Best For |
|-------|--------|----------|
| Rachel | Female | General, tutorials |
| Adam | Male | Tech, reviews |
| Sam | Male | Energetic, vlogs |
| Bella | Female | Calm, wellness |
| Antoni | Male | Professional |
| Grace | Female | Friendly |

---

## 3.2 Voice Customization

### Parameters

```python
# Advanced voice generation
audio = generate(
    text="Your script...",
    voice="Rachel",
    
    # Voice settings
    voice_settings={
        "stability": 0.5,        # 0-1 (more consistent)
        "similarity_boost": 0.8, # 0-1 (more similar)
        "style": 0.5,           # 0-1 (exaggeration)
        "use_speaker_boost": True
    },
    
    # Model
    model="eleven_multilingual_v2"
)
```

### Voice Settings by Genre

| Genre | Stability | Style | Similarity |
|-------|-----------|-------|------------|
| Tutorial | 0.7 | 0.3 | 0.8 |
| Storytime | 0.5 | 0.6 | 0.7 |
| Review | 0.6 | 0.4 | 0.8 |
| Energetic | 0.4 | 0.7 | 0.7 |
| Calm | 0.8 | 0.2 | 0.9 |

---

## 3.3 Murf AI

### Setup

```python
# Murf API (requires account)
import requests

def generate_murf(text, voice_id, api_key):
    url = "https://api.murf.ai/v1/speech/generate"
    
    headers = {
        "Content-Type": "application/json",
        "api-key": api_key
    }
    
    data = {
        "text": text,
        "voiceId": voice_id,
        "style": "conversational",
        "speed": 1.0,
        "pitch": 0,
        "format": "mp3"
    }
    
    response = requests.post(url, json=data, headers=headers)
    
    # Get audio URL from response
    return response.json()["audioFile"]
```

### Voice IDs

```python
MURF_VOICES = {
    "en-US": [
        "en-US-natalie",  # Female, clear
        "en-US-marcus",   # Male, deep
        "en-US-amy",      # Female, friendly
        "en-US-roger",    # Male, professional
    ]
}
```

---

## 3.4 Voice Cloning

### Creating Custom Voice

```python
# ElevenLabs voice cloning
from elevenlabs import VoiceLab

# Upload samples (10-30 min of audio)
voice_lab = VoiceLab.from_api(api_key)

# Create voice
voice = voice_lab.create_voice(
    name="MyBrandVoice",
    description="Professional brand voice",
    files=["sample1.mp3", "sample2.mp3", "sample3.mp3"]
)

# Generate with custom voice
audio = generate(
    text="Your script...",
    voice=voice
)
```

---

## 3.5 Multi-Language Voices

### Language Support

```python
# ElevenLabs multilingual
audio = generate(
    text="Bonjour, comment allez-vous?",
    voice="French",
    model="eleven_multilingual_v2"
)

# Supported languages:
# English, Spanish, French, German, Italian,
# Portuguese, Polish, Dutch, Russian, Japanese,
# Korean, Chinese, Arabic, Hindi, Swedish,
# Norwegian, Danish, Finnish, Icelandic
```

### Language Code Reference

```python
LANGUAGE_MAP = {
    "en": "English",
    "es": "Spanish", 
    "fr": "French",
    "de": "German",
    "it": "Italian",
    "pt": "Portuguese",
    "pl": "Polish",
    "nl": "Dutch",
    "ru": "Russian",
    "ja": "Japanese",
    "ko": "Korean",
    "zh": "Chinese",
    "ar": "Arabic",
    "hi": "Hindi"
}
```

---

## 3.6 Voiceover Workflow

### Complete Pipeline

```python
class VoiceoverPipeline:
    def __init__(self, api_key):
        self.eleven = ElevenLabs(api_key)
    
    def create_voiceover(self, script, output_file):
        """Complete voiceover pipeline"""
        
        # Clean script
        clean_script = self.clean_script(script)
        
        # Split into chunks (if long)
        chunks = self.split_script(clean_script)
        
        # Generate audio for each chunk
        audio_files = []
        for i, chunk in enumerate(chunks):
            audio = self.eleven.generate(
                text=chunk,
                voice="Rachel",
                model="eleven_multilingual_v2"
            )
            audio_files.append(audio)
        
        # Concatenate audio
        final_audio = self.concatenate(audio_files)
        
        # Save
        self.save(final_audio, output_file)
        
        return output_file
    
    def clean_script(self, script):
        """Remove special characters for TTS"""
        # Remove brackets, asterisks, etc.
        return script.replace("[", "").replace("]", "")
    
    def split_script(self, script, max_chars=2500):
        """Split long scripts"""
        # Split by sentences
        # Group into chunks of max_chars
        pass
```

---

## 3.7 Voice Processing

### Audio Enhancement

```python
import pydub
from pydub import AudioSegment

def enhance_audio(audio_file):
    """Enhance audio quality"""
    
    audio = AudioSegment.from_mp3(audio_file)
    
    # Normalize volume
    audio = audio.normalize()
    
    # Remove silence
    audio = audio.strip_silence(silence_thresh=-40)
    
    # Compress (reduce dynamic range)
    audio = audio.compress_dynamic_range()
    
    # Export
    audio.export(audio_file, format="mp3")
    
    return audio_file
```

### Adding Music

```python
def add_background_music(voice_file, music_file, volume=-20):
    """Add background music to voiceover"""
    
    voice = AudioSegment.from_mp3(voice_file)
    music = AudioSegment.from_mp3(music_file)
    
    # Reduce music volume
    music = music - abs(volume)
    
    # Loop music to match voice length
    if len(music) < len(voice):
        loops = len(voice) // len(music) + 1
        music = music * loops
    
    # Overlay
    combined = music.overlay(voice)
    
    combined.export("final.mp3", format="mp3")
```

---

## Key Takeaways

✅ ElevenLabs = best quality
✅ Customize voice settings
✅ Clone your brand voice
✅ Add background music
✅ Batch process for efficiency

---

*Module 3 Complete! Next: AI Video Generation 🎬*
