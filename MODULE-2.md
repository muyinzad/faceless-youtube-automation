# 🎬 Faceless YouTube - Module 2
## AI Script Generation

---

## 2.1 ChatGPT Script Templates

### Viral Script Formula

```python
"""
Prompt for YouTube Script:

Create a viral YouTube script about [TOPIC].

Requirements:
- Hook (first 10 seconds): Attention-grabbing question or statement
- Problem: Explain the problem your audience faces
- Solution: Provide the solution
- Examples: 2-3 concrete examples
- Call to Action: Subscribe and like

Tone: [energetic/calm/professional]
Length: [X] minutes
Audience: [description]

Format:
[HOOK]
[INTRO]
[BODY]
[OUTRO]
"""
```

### Script Template - Educational

```
Title: [How to/Viral Topic]

[HOOK - 0:00-0:15]
"Want to [benefit]? In this video, I'll show you [topic]..."

[INTRO - 0:15-0:30]
"Welcome! I'm [name] and today we're going to [topic]..."

[BODY - 0:30-X:00]
"First, [point 1]"
"Second, [point 2]"
"Third, [point 3]"

[OUTRO - last 30 seconds]
"To recap: [3 key points]"
"If you enjoyed this, subscribe!"
"See you in the next video!"
```

---

## 2.2 Viral Script Formulas

### Listicle Formula

```
Title: [Number] [Topic] That Will [Benefit]

HOOK: "Number [X] will shock you..."
1. [Point 1] - [explain why]
2. [Point 2] - [explain why]
...
[Number]. [Biggest one] - [explain]

CTA: "Which one surprised you? Comment below!"
```

### Storytime Formula

```
Title: How I [Achievement]

HOOK: "I almost quit when [struggle]..."
- Set the scene
- Build tension
- The turning point
- The success
- Lessons learned

CTA: "If you want more stories, subscribe!"
```

### Tutorial Formula

```
Title: How to [Topic] in [Time]

HOOK: "This is the only tutorial you'll need..."
- Prerequisites
- Step 1: [detailed]
- Step 2: [detailed]
- Step 3: [detailed]
- Common mistakes
- Pro tips

CTA: "Save this video for later!"
```

---

## 2.3 Claude for Scripts

### Advanced Script Prompt

```
You are a YouTube script writer specializing in viral content.

Create a [LENGTH]-minute script for a [NICHE] YouTube video.

The video topic is: [TOPIC]

Requirements:
- Hook: Attention-grabbing first 10-15 seconds
- Problem: Identify viewer pain point
- Solution: Clear actionable advice
- Storytelling: Include 1-2 relevant stories/examples
- Pacing: Fast-paced, no fluff
- Keywords: Naturally include [KEYWORDS]
- CTA: Include subscribe CTA

Tone: [energetic/informative/funny]
Style: [educational/entertaining/inspirational]

Output format:
[TIMESTAMP] - [CONTENT]
```

---

## 2.4 Batch Script Creation

### Weekly Content System

```python
class YouTubeScriptGenerator:
    def __init__(self, openai_key):
        self.client = OpenAI(api_key=openai_key)
        self.niches = {
            'tech': ['review', 'tutorial', 'comparison'],
            'finance': ['tips', 'explainer', 'stocks'],
            'lifestyle': ['tips', 'motivation', 'organization'],
            'gaming': ['review', 'walkthrough', 'tutorial']
        }
    
    def generate_week_content(self, niche, topics):
        """Generate a week of content"""
        
        scripts = []
        
        for topic in topics:
            script = self.generate_script(
                niche=niche,
                topic=topic,
                format='tutorial'  # or listicle, storytime
            )
            scripts.append(script)
        
        return scripts
    
    def generate_script(self, niche, topic, format):
        """Generate single script"""
        
        prompt = f"""Create a 5-minute YouTube script about {topic} in {niche} niche.
        
Format: {format}
Include hook, body, and CTA.
"""
        
        response = self.client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}]
        )
        
        return response.choices[0].message.content
```

---

## 2.5 SEO Optimization

### Keyword Integration

```python
def optimize_script_for_seo(script, keywords):
    """Optimize script with keywords"""
    
    # Add keywords naturally
    # Title: Front-load primary keyword
    # First 100 words: Include primary + secondary
    # Throughout: Sprinkle related keywords
    
    optimized = script
    
    # Add to hook
    optimized = optimized.replace(
        "In this video,",
        f"In this {keywords['primary']} video,"
    )
    
    return optimized
```

### Tag Suggestions

```python
SCRIPT_TAGS = {
    'how-to': ['how to', 'tutorial', 'guide', 'tips'],
    'listicle': ['top', 'best', 'ranking', 'number'],
    'review': ['review', 'vs', 'comparison', 'honest'],
    'story': ['story', 'journey', 'experience', 'how i']
}
```

---

## 2.6 Script Length Guide

### Timing Formula

| Length | Word Count | Segments |
|--------|------------|----------|
| 3 min | ~450 words | 2-3 points |
| 5 min | ~750 words | 3-4 points |
| 8 min | ~1200 words | 4-5 points |
| 10 min | ~1500 words | 5-6 points |
| 15 min | ~2250 words | 6-8 points |

### Word Pace
- Normal: 130-150 words/minute
- Energetic: 150-170 words/minute
- Educational: 120-140 words/minute

---

## 2.7 Viral Hook Templates

### Attention Grabbers

```
1. "This [X] changed everything..."
2. "You're doing [X] wrong..."
3. "What if I told you [X]..."
4. "The secret nobody tells you about [X]..."
5. "I tried [X] for 30 days - here's what happened..."
6. "This is why [X] is dying..."
7. "You need to stop [X] immediately..."
8. "The [X] hack nobody knows about..."
```

---

## Key Takeaways

✅ Use proven formulas
✅ Batch create content
✅ Optimize for SEO
✅ Hook first, CTA last
✅ Test and iterate

---

*Module 2 Complete! Next: AI Voiceover 🎬*
