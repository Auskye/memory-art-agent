# memory-art-agent
A multimodal AI agent that transforms personal photos into emotional artworks by understanding memories, preserving visual anchors, and reconstructing atmosphere.


# Overview

Current AI image generation tools focus on creating visually appealing images, but often ignore the emotional meaning behind personal photos.

A meaningful photo is not only about what people see, but what people remember.

Memory Art Agent is designed to bridge this gap by combining:
- Vision understanding
- Memory reasoning
- Creative direction
- Image editing
- Quality evaluation

The goal is not to decorate a photo, but to reconstruct the feeling behind a moment.


## Core Philosophy

> Don't decorate the memory.
> Reconstruct the feeling.

Traditional AI image generation:

Photo → Style Transfer → Image


Memory Art Agent:

Photo + Personal Memory

↓

Emotion Understanding

↓

Visual Metaphor

↓

Selective Reconstruction

↓

Emotional Artwork


## Problem

Traditional AI image tools usually optimize for:

- Visual style
- Image quality
- Aesthetic appearance

However, personal photos contain deeper meanings:

- A place where someone felt free
- A moment shared with friends
- A quiet afternoon in the sunlight

The challenge is:

How can AI understand what should be preserved and what can be reimagined?



## Agent Workflow


User Photo + Memory Description

↓

Vision Agent
(Scene understanding)

↓

Memory Agent
(Emotion extraction)

↓

Anchor Agent
(Identify what must be preserved)

↓

Creative Director Agent
(Select visual language)

↓

Image Editing Agent
(Reconstruct artwork)

↓

Critic Agent
(Quality evaluation)

↓

Final Artwork


Vision Agent

Understands:
- objects
- people
- environment
- lighting
- composition



## 🧩 Core Components

Memory Art Agent is composed of multiple specialized agents and skills that collaborate to transform personal photos into emotional artworks.

---

## 1. Vision Agent

### Purpose

Understand the visual content of the uploaded photo.

### Responsibilities

- Detect scene and objects
- Identify people, landmarks, and important elements
- Analyze lighting, color, and composition
- Extract visual information for downstream reasoning

### Output Example

```json
{
  "scene": "cafe brunch",
  "objects": [
    "person",
    "food",
    "table",
    "plants"
  ],
  "lighting": "warm indoor sunlight",
  "composition": "human-centered"
}



