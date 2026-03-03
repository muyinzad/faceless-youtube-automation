# 🎬 Faceless YouTube - Module 4
## AI Video Generation

---

## 4.1 Runway Gen-2

### Getting Started

```python
# Runway API (via unofficial or official when available)
# Most use the web interface

# Steps:
# 1. Go to runwayml.com
# 2. Sign up / Login
# 3. Go to Gen-2
# 4. Enter prompt
# 5. Generate video
```

### Prompt Templates

```
Video Generation Prompts:

1. "Cinematic aerial view of [location], golden hour, 
   professional cinematography, 4k"

2. "Abstract colorful particles flowing, mesmerizing,
   neon colors, dark background, 3d render"

3. "Close-up of [subject], macro lens, soft lighting,
   slow motion, documentary style"

4. "Time-lapse of [city] at night, traffic lights,
   cyberpunk aesthetic, neon signs"

5. "Animated [character] walking, cartoon style,
   vibrant colors, pixar quality"
```

### Settings

| Parameter | Options | Best For |
|-----------|---------|----------|
| Duration | 3-4 sec | Clips |
| Aspect | 16:9, 9:16, 1:1 | Different formats |
| Motion | Low/Medium/High | Control |
| Seed | Random | Variations |

---

## 4.2 Pika Labs

### Setup

```python
# Pika Labs - pika.art

# Use web interface:
# 1. Sign up at pika.art
# 2. Enter prompt or upload image
# 3. Generate video
# 4. Download
```

### Prompt Examples

```
Text-to-Video:
"a beautiful woman walking through neon city, 
cyberpunk, rain, cinematic, 4k"

Image-to-Video:
"Upload image + prompt for movement"

Style Prompts:
- Anime
- 3D Animation
- Live Action
- Documentary
- Cinematic
```

---

## 4.3 InVideo AI

### Automated Video Creation

```python
# InVideo AI - invideo.io

# Workflow:
# 1. Enter topic
# 2. AI generates script
# 3. AI adds visuals
# 4. AI adds voiceover
# 5. Edit and export
```

### Templates

```python
INVVIDEO_TEMPLATES = {
    "tutorial": "How-to guides",
    "explainer": "Product/service explanations",
    "listicle": "Top 10 lists",
    "review": "Product reviews",
    "comparison": "Vs. videos",
    "story": "Narrative content"
}
```

---

## 4.4 Canva AI Video

### Quick Videos

```
# Canva Video Features:

1. Text to Design
   - Magic Design

2. AI Image Generation
   - Generate images for video

3. Auto-animate
   - Animate elements

4. Beat Sync
   - Match to music
```

---

## 4.5 Video Types for Faceless Content

### Animated Slideshow

```python
# Create automated slideshow:
# 1. Generate voiceover
# 2. Create images for each section
# 3. Animate transitions
# 4. Add background music
```

### B-Roll Stacking

```
Content Type: Talking Head Alternative

Method:
1. Script + Voiceover
2. Get B-roll clips
3. Stack: B-roll on bottom, text overlay on top
4. Add voiceover
5. Result: Professional-looking video
```

### Stock Footage + Voiceover

```python
# Best Stock Sites:
# - Pexels (free)
# - Pixabay (free)
# - Shutterstock (paid)
# - Adobe Stock (paid)

# Workflow:
# 1. Get script
# 2. Search relevant stock
# 3. Download clips
# 4. Edit with voiceover
# 5. Add music
```

---

## 4.6 Video Automation Pipeline

### Complete Workflow

```python
class VideoAutomation:
    def __init__(self):
        self.images = ImageGenerator()
        self.voice = VoiceoverPipeline()
        self.editor = VideoEditor()
    
    def create_video(self, topic, style):
        """Full automated video creation"""
        
        # Step 1: Generate script
        script = self.generate_script(topic)
        
        # Step 2: Generate voiceover
        voice_file = self.voice.create(script)
        
        # Step 3: Generate images
        images = self.images.create_for_script(script)
        
        # Step 4: Create video
        video = self.editor.create_slideshow(
            images=images,
            voiceover=voice_file,
            style=style
        )
        
        return video
```

---

## 4.7 Best Practices

### Quality Checklist

- [ ] Consistent visual style
- [ ] High-res images (at least 1080p)
- [ ] Smooth transitions
- [ ] Voiceover synced
- [ ] Background music not too loud
- [ ] No jarring cuts
- [ ] Professional thumbnail

### Settings Reference

| Platform | Resolution | Format | Length |
|----------|-----------|--------|--------|
| YouTube | 1920x1080 | MP4 | 8-15 min |
| Shorts | 1080x1920 | MP4 | 60 sec |
| Facebook | 1080x1080 | MP4 | 1-3 min |
| Instagram | 1080x1350 | MP4 | 30-60 sec |

---

## Key Takeaways

✅ Runway/Pika = AI generation
✅ InVideo = full automation
✅ Stock footage = easy content
✅ Batch create for efficiency
✅ Maintain quality standards

---

*Module 4 Complete! Next: Automated Editing 🎬*
